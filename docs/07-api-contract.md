# Contrato da API REST

Versão 0.1 | 12 de dezembro de 2026 | Preliminar

## 1. Objetivo e âmbito

Define-se o contrato de comunicação entre a aplicação Android, o backend e o simulador IoT do SMART-MAIL-IoT. A especificação estabelece recursos, operações, formatos de dados, permissões e respostas esperadas, permitindo o desenvolvimento independente dos componentes. Não constitui uma API implementada nem um resultado de ensaio.

A aplicação utilizará Retrofit e Gson, seguindo a abordagem lecionada em DAM. O backend previsto em Python/FastAPI aplicará as regras de negócio e acederá ao PostgreSQL. O simulador em consola utilizará uma credencial própria. A API não depende do serviço Java de identidades digitais. A abertura física, as notificações push e a identidade digital dos utilizadores permanecem fora do contrato inicial.

Referências internas: [requisitos](02-requirements.md), [casos de uso](03-use-cases.md), [arquitetura](04-architecture.md), [modelo conceptual](05-data-model.md), [modelo relacional](06-relational-model.md) e [regras de avaliação](references/dam-assessment-rules.md). O desenvolvimento da API não é objeto direto de avaliação em DAM, mas a interação da aplicação com a API é exigida.

## 2. Convenções de comunicação

- Prefixo de versão `/api/v1`. O endereço de alojamento permanece por definir. O ambiente de avaliação utilizará HTTPS.
- Pedidos e respostas com corpo em JSON (`application/json`). Nomes de campos em inglês e snake_case. Os identificadores de entidades são UUID representados como texto, exceto o identificador público do equipamento e o identificador de origem do evento.
- Datas e horas em formato ISO 8601/RFC 3339 com fuso horário explícito; respostas normalizadas em UTC. A aplicação apresenta a hora local.
- GET consulta, POST cria ou executa operações, PATCH altera parcialmente e DELETE remove uma associação ou revoga uma autorização. As operações de remoção não implicam eliminação física dos registos históricos.
- Respostas de listas contêm `items`, `limit` e `offset`. Limite inicial proposto de 20 e máximo de 100; offset não negativo. Ordem estável por data e identificador quando aplicável. A ordenação por data de ocorrência não substitui a ordem de receção. A paginação por offset pode variar perante inserções concorrentes, limitação aceite inicialmente.
- Campos desconhecidos ou não previstos em pedidos de escrita são rejeitados. Nos PATCH, um campo omitido mantém o valor anterior; null só é válido quando explicitamente permitido.
- Mensagens de erro públicas não contêm detalhes internos, SQL, tokens, credenciais ou dados de outras contas. A interface traduz códigos de erro para português de Portugal.

## 3. Autenticação e autorização

### 3.1. Utilizadores

O início de sessão devolve um JWT de acesso, enviado nos pedidos protegidos através de `Authorization: Bearer <access_token>`. Propõe-se uma validade inicial configurável de 30 minutos, sem mecanismo de renovação nesta versão. O servidor valida assinatura, algoritmo permitido, emissor, audiência, expiração e identificador da conta (`sub`). O token não contém permissões definitivas sobre dispositivos nem dados sensíveis. As palavras-passe são verificadas através de hash adaptativo com salt (Argon2id proposto).

O token é mantido inicialmente em memória. Terminar sessão elimina o token e os dados privados locais; um JWT anteriormente copiado permanece válido até expirar, na ausência de revogação no servidor. A persistência segura, renovação, revogação imediata de tokens e biometria são evoluções condicionadas. SharedPreferences guarda apenas preferências não sensíveis. As permissões sobre cada recurso são consultadas no servidor em todos os pedidos, incluindo após revogação ou expiração de uma autorização.

### 3.2. Equipamentos e simulador

O equipamento utiliza `Authorization: Bearer <device_secret>` exclusivamente na rota de ingestão. O segredo aleatório de elevada entropia é provisionado fora da aplicação, entregue por canal protegido e verificado no backend através de um verificador protegido. A rota utiliza o identificador público do equipamento, que não é um segredo. A credencial tem de corresponder ao equipamento, estar válida e não revogada. JWT de utilizador não é aceite na rota IoT, nem uma credencial IoT nas rotas de utilizador. Não se publicam segredos de demonstração no GitHub.

### 3.3. Regras por recurso

| Operação | Visitante | Proprietário | Convidado válido | Equipamento |
|---|---|---|---|---|
| Registo e autenticação | Sim | Sim | Sim | Não |
| Perfil próprio e listagem de dispositivos | Não | Sim | Sim | Não |
| Associação de dispositivo disponível | Não | Sim, enquanto conta autenticada | Sim, enquanto conta autenticada | Não |
| Estado, histórico e alertas autorizados | Não | Sim | Sim | Não |
| Editar, remover e gerir acessos | Não | Sim | Não | Não |
| Ingestão de telemetria | Não | Não | Não | Apenas o próprio |

Proprietário e convidado são papéis relativos ao dispositivo, não categorias globais da conta. Um utilizador autenticado sem qualquer dispositivo também pode associar um equipamento disponível. A administração e o provisionamento iniciais são operações internas, não endpoints públicos deste contrato.

## 4. Catálogo de operações

Os caminhos seguintes são relativos a `/api/v1`. P1 identifica o núcleo e P2 uma funcionalidade complementar.

| ID | Método e caminho | Sucesso | Acesso | Prioridade | Rastreabilidade |
|---|---|---|---|---|---|
| API-01 | POST `/auth/register` | 201 | Público | P1 | RF-001, UC-01 |
| API-02 | POST `/auth/login` | 200 | Público | P1 | RF-002, UC-02 |
| API-03 | GET `/users/me` | 200 | Conta | P2 | RF-004, UC-05 |
| API-04 | PATCH `/users/me` | 200 | Conta | P2 | RF-004, UC-05 |
| API-05 | GET `/devices` | 200 | Conta | P1 | RF-006, UC-07 |
| API-06 | POST `/devices/activate` | 201 | Conta | P1 | RF-007 a RF-010, UC-08 |
| API-07 | GET `/devices/{device_id}` | 200 | Proprietário/convidado | P1 | RF-012, RF-013, UC-09 |
| API-08 | PATCH `/devices/{device_id}` | 200 | Proprietário | P1 | RF-009, RF-010, UC-12 |
| API-09 | DELETE `/devices/{device_id}/association` | 204 | Proprietário | P1 | RF-011, UC-13 |
| API-10 | GET `/events` | 200 | Conta | P1 | RF-014, RF-015, UC-10 |
| API-11 | GET `/devices/{device_id}/statistics` | 200 | Proprietário/convidado | P2 | RF-016, UC-10 |
| API-12 | GET `/devices/{device_id}/accesses` | 200 | Proprietário | P1 | RF-018, UC-14 |
| API-13 | POST `/devices/{device_id}/accesses` | 201 | Proprietário | P1 | RF-019, UC-14 |
| API-14 | PATCH `/devices/{device_id}/accesses/{access_id}` | 200 | Proprietário | P1 | RF-020, UC-14 |
| API-15 | DELETE `/devices/{device_id}/accesses/{access_id}` | 204 | Proprietário | P1 | RF-021, UC-14 |
| API-16 | GET `/alerts` | 200 | Conta | P1 | RF-023, UC-11 |
| API-17 | PATCH `/alerts/{alert_id}` | 200 | Destinatário autorizado | P2 | RF-024, UC-11 |
| API-18 | POST `/iot/devices/{public_identifier}/events` | 201 ou 200 | Equipamento | P1 | RF-031, RF-032, UC-15 |

RF-003 é satisfeito inicialmente no cliente através do fim da sessão local, conforme secção 3. RF-022 e RF-032 são transversais. RF-026 a RF-030 são operações locais ou de navegação; não se criam endpoints sem necessidade. RF-005, RF-017, RF-025 e RF-033 a RF-035 permanecem condicionados à evolução prevista. A leitura QR e o GPS são operações locais que fornecem dados à associação ou edição.

## 5. Representações e validação de dados

Os limites apresentados são decisões preliminares para revisão antes da implementação, não exigências do professor. Nomes de conta e dispositivo têm entre 1 e 80 caracteres após remoção de espaços exteriores. O e-mail é validado, limitado a 254 caracteres e normalizado para minúsculas segundo a política inicial de conta, de forma consistente no registo, login e convite. A palavra-passe não sofre normalização nem truncagem; comprimento proposto de 12 a 128 caracteres, sem regras arbitrárias de composição. A confirmação da palavra-passe é validada na interface e não transmitida nem persistida. Latitude e longitude devem estar ambas presentes ou ambas ausentes, com intervalos definidos no modelo relacional.

### 5.1. Conta e sessão

API-01 recebe `name`, `email`, `password`. API-02 recebe `email`, `password`. API-03 e API-04 devolvem a representação pública da própria conta, com `user_id`, `name`, `email`, `created_at`. API-04 aceita apenas `name`. API-01 não inicia automaticamente uma sessão; o cliente apresenta o ecrã de autenticação. E-mail duplicado origina 409. Credenciais inválidas originam 401 com mensagem genérica; aplicar limitação de tentativas no servidor. Nunca devolver `password_hash`.

Exemplo de resposta de API-02 (valores fictícios):

```json
{
  "access_token": "<token-ilustrativo>",
  "token_type": "bearer",
  "expires_in": 1800
}
```

### 5.2. Dispositivos

API-05 devolve dispositivos próprios e convidados com autorização válida, incluindo a modalidade de acesso `owner` ou `guest`. API-06 recebe `public_identifier`, `activation_code`, `name` e, opcionalmente, `latitude` e `longitude`. O QR contém apenas identificação e, se definido no provisionamento, o comprovativo de ativação de uso único; existe introdução manual. O servidor valida e consome o comprovativo na mesma transação que atribui a propriedade. Não devolver o código de ativação. API-07 devolve a mesma representação da listagem, incluindo o estado atual. API-08 permite alterar nome ou coordenadas; enviar ambos os campos de localização para alterar ou remover a localização. As coordenadas precisas são devolvidas apenas ao proprietário, por minimização de dados.

Exemplo de resposta de API-07:

```json
{
  "device_id": "550e8400-e29b-41d4-a716-446655440000",
  "public_identifier": "SMART-DEMO-001",
  "device_type": "mailbox",
  "name": "Habitação principal",
  "access_role": "owner",
  "latitude": null,
  "longitude": null,
  "state": {
    "mail_present": true,
    "parcel_present": null,
    "door_state": "closed",
    "battery_level": 87,
    "last_seen_at": "2026-12-12T12:15:00Z",
    "updated_at": "2026-12-12T12:15:00Z",
    "connection_status": "online"
  }
}
```

Tipos iniciais `mailbox` e `parcel_locker`. Porta `open`, `closed` ou null. Ligação `online`, `offline` ou `unknown`, derivada da última receção válida e de um limiar configurado. Quando não há observação, devolver `state: null`; não inferir ausência de correio. A interface informa a data de atualização e assinala dados desatualizados.

API-09 exige confirmação no cliente e validação de propriedade no servidor. Segue provisoriamente a proposta do modelo relacional de marcar o dispositivo como retirado, revogar credenciais e acessos e preservar eventos sem permitir nova associação. Esta opção carece de aprovação e conciliação explícita com RN-007 e o modelo de Chen antes da implementação; a transferência não integra o âmbito atual.

### 5.3. Eventos e estatísticas

API-10 aceita filtros opcionais `device_id`, `event_type`, `from`, `to`, `limit`, `offset`. O intervalo é semiaberto [from, to), em UTC, sendo rejeitado se o início não anteceder o fim. Ordenar por `occurred_at` e `event_id`, decrescentes. Cada item contém `event_id`, `device_id`, `event_type`, `occurred_at`, `received_at` e `event_data`. Apenas são devolvidos eventos de dispositivos atualmente autorizados. Para convidados, restringir a ocorrência ao período da autorização válida, decisão preliminar de minimização de histórico. API-11 recebe `from` e `to` obrigatórios e devolve contagens `mail_received_count`, `parcel_received_count` e `door_opened_count`, aplicando a mesma política de visibilidade. As contagens são de eventos e não de objetos individuais.

### 5.4. Autorizações

API-12 lista `access_id`, `user_id`, `name`, `email`, `granted_at`, `valid_from`, `valid_until`, `revoked_at` e `status`. O estado é derivado no servidor (`scheduled`, `active`, `expired`, `revoked`). API-13 recebe `email`, `valid_from` opcional (omissão significa início imediato) e `valid_until` (null significa permanente). A data de início não antecede a concessão, a data de fim é posterior à de início. Não conceder ao proprietário, a contas inexistentes ou quando existe uma autorização não revogada para o par. API-14 aceita alterações de `valid_until` e, apenas antes de a autorização começar, `valid_from`. Permite prolongar uma autorização ainda válida, sem alterar retroativamente o intervalo inicial. Para evitar conceder acesso histórico ao período de interrupção, deve encerrar-se a autorização expirada e criar uma nova quando se pretende reativá-la. Assim, API-14 não reativa autorizações expiradas nesta versão, refinamento a conciliar com o modelo relacional. API-15 revoga a autorização após confirmação, sem eliminar o histórico. O identificador da autorização tem de pertencer ao dispositivo indicado no caminho.

### 5.5. Alertas

API-16 aceita `device_id`, `unread`, `limit`, `offset`; devolve `alert_id`, `device_id`, `event_id` opcional, `alert_type`, `severity`, `created_at`, `read_at`. Apenas o destinatário com acesso atual ao dispositivo pode consultar o alerta. API-17 aceita `{ "read": true }` e atribui `read_at` no servidor, preservando a primeira data de leitura em reenvios. Não altera alertas de outros destinatários. Domínios de gravidade `info`, `warning`, `critical`. Alertas de revogação que permaneçam visíveis após perda de acesso ficam fora desta versão até existir uma política específica.

## 6. Contrato de ingestão IoT

API-18 recebe um identificador de origem estável por acontecimento, tipo, instante e uma observação completa dos sensores disponíveis. O simulador conserva o identificador em caso de reenvio. A observação é guardada em `mail_events.event_data` e utilizada para atualizar `device_states`.

```json
{
  "source_event_id": "demo-event-00042",
  "event_type": "mail_received",
  "occurred_at": "2026-12-12T12:15:00Z",
  "event_data": {
    "mail_present": true,
    "parcel_present": null,
    "door_state": "closed",
    "battery_level": 87
  }
}
```

Tipos iniciais `mail_received`, `parcel_received`, `door_opened`, `door_closed`, `state_updated`, `heartbeat`. Os quatro campos da observação são obrigatórios, podendo ser nulos para sensores indisponíveis. `mail_received` exige presença de correio verdadeira; `parcel_received` exige presença de encomenda verdadeira; `door_opened` e `door_closed` exigem estados coerentes. `battery_level` é inteiro entre 0 e 100 ou null. `source_event_id` tem 1 a 128 caracteres. `occurred_at` não pode exceder uma tolerância futura configurável em relação ao relógio do servidor; um valor inicial de cinco minutos é proposto para o simulador, sujeito a validação. Os eventos de teste representam observações simuladas, não medições físicas.

Um novo evento válido devolve 201 e `event_id`, `received_at`, `duplicate: false`. Reenvio idêntico devolve 200 com o mesmo identificador e `duplicate: true`; conteúdo diferente para a mesma chave de origem devolve 409. Comparar conteúdo validado e normalizado, não a ordem textual dos campos JSON. As credenciais e o dispositivo são validados antes da deduplicação.

O evento, a projeção de estado e os alertas associados são tratados transacionalmente. Para esta versão, propõe-se observação completa em vez de atualizações parciais. O estado dos sensores corresponde ao último evento aceite por ordem (`occurred_at`, `source_event_id`), com desempate determinístico; `updated_at` indica a receção do evento que produziu essa projeção. `last_seen_at` representa a receção de um evento novo e válido, mesmo atrasado; uma duplicação não altera a projeção nem gera alertas. O evento atrasado permanece no histórico sem substituir um estado mais recente. O servidor pode consultar o histórico para comparar a ordem, sem acrescentar já colunas ao modelo relacional. A política depende de relógios suficientemente fiáveis; firmware real poderá exigir sequência monotónica, gestão de reinícios e proteção adicional contra repetição indevida.

## 7. Geração de alertas

| Condição | Tipo de alerta | Gravidade | Prioridade |
|---|---|---|---|
| Evento de correio | `mail_received` | info | P1 |
| Evento de encomenda | `parcel_received` | info | P1 |
| Transição para bateria abaixo do limiar configurado | `low_battery` | warning | P1 |
| Ausência de comunicação além do limiar | `device_offline` | warning | P1 |
| Porta aberta além do limiar | `door_open_too_long` | warning | P1 |

Os limiares serão configurados antes dos testes; não correspondem a propriedades já medidas do hardware. Os alertas temporais exigem uma rotina no backend, independente de pedidos Android, com deduplicação por episódio e rearme quando a condição termina. A primeira implementação poderá demonstrar os alertas de evento e acrescentar os temporais em tarefa própria. Uma porta aberta não demonstra acesso indevido; alertas críticos de violação dependem de evidência e regras ainda não definidas. Destinatários são selecionados com base nas autorizações válidas no instante da geração e a visibilidade é reavaliada na consulta. As regras de alerta devem ser testadas com valores configurados e dados de demonstração.

## 8. Tratamento de erros

Formato uniforme proposto, incluindo adaptação das respostas de validação do FastAPI:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "fields": [{"field": "name", "code": "INVALID_LENGTH"}]
  }
}
```

`fields` é opcional. O Android apresenta mensagens em português de Portugal a partir dos códigos, recorrendo a uma mensagem genérica para erros desconhecidos.

| HTTP | Código exemplificativo | Comportamento esperado |
|---|---|---|
| 400 | INVALID_REQUEST | Corrigir formato inválido |
| 401 | INVALID_CREDENTIALS / INVALID_TOKEN | Autenticar novamente quando aplicável |
| 403 | FORBIDDEN | Operação não permitida num recurso visível |
| 404 | NOT_FOUND | Recurso inexistente ou não visível; evitar revelar existência de recursos de terceiros |
| 409 | EMAIL_ALREADY_USED / ACTIVATION_UNAVAILABLE / ACCESS_CONFLICT / EVENT_CONFLICT | Resolver conflito sem duplicar operações |
| 422 | VALIDATION_ERROR | Corrigir campos inválidos |
| 429 | RATE_LIMITED | Respeitar intervalo de nova tentativa |
| 500 | INTERNAL_ERROR | Informar falha, sem expor detalhes internos |
| 503 | SERVICE_UNAVAILABLE | Informar indisponibilidade temporária |

A ausência de rede não é um código HTTP. O cliente distingue timeout, erro de transporte, resposta HTTP e resposta JSON inválida. Após timeout de uma escrita, consultar o estado antes de repetir operações não idempotentes. Uma resposta 204 não possui corpo. Limitar tentativas de login, registo e ativação; a política concreta será definida na implementação.

## 9. Critérios de validação previstos

| ID | Cenário | Resultado esperado |
|---|---|---|
| AT-API-01 | Registo válido, duplicado e inválido | Conta única e rejeição de dados inválidos |
| AT-API-02 | Login válido, errado e token expirado | JWT válido apenas no primeiro caso; 401 nos restantes |
| AT-API-03 | Conta sem dispositivos | Lista vazia, não erro |
| AT-API-04 | Dois pedidos concorrentes de ativação | Apenas um atribui propriedade e consome a credencial |
| AT-API-05 | Convidado tenta editar e alterar identificadores | Operação rejeitada e dados intactos |
| AT-API-06 | Autorização temporária expira ou é revogada | Novas consultas protegidas rejeitadas |
| AT-API-07 | Remoção confirmada | Acesso bloqueado; histórico preservado; reativação rejeitada conforme política proposta |
| AT-API-08 | Evento repetido ou com conteúdo alterado | 200 sem duplicação, ou 409 se divergente |
| AT-API-09 | Evento atrasado | Histórico atualizado; projeção não regredida |
| AT-API-10 | Credenciais de equipamento incorretas | Ingestão rejeitada sem persistência |
| AT-API-11 | Filtros e estatísticas | Apenas dados autorizados e correspondentes ao intervalo |
| AT-API-12 | Leitura de alerta por dois destinatários | Estados de leitura independentes |
| AT-API-13 | Sensor sem leitura e ligação indisponível | Estado desconhecido ou desatualizado, nunca inventado |
| AT-API-14 | Rede indisponível e erro inesperado | Mensagem adequada, sem sucesso fictício |

Os cenários serão executados em ambiente de teste com dados fictícios realistas e credenciais não publicadas. Não existem ainda resultados de execução.

## 10. Decisões pendentes e evolução

A política de remoção e de acesso histórico, a renovação de autorizações expiradas, as regras de alertas temporais, os limites de entrada, a validade de sessão, o provisionamento e o alojamento exigem revisão. A especificação propõe soluções iniciais e identifica divergências a conciliar com os documentos anteriores; não altera automaticamente regras já versionadas. Posteriormente, a implementação FastAPI deverá disponibilizar uma especificação OpenAPI verificável e permitir comparar o contrato com os endpoints reais. Não se introduz nesta etapa uma implementação, esquema SQL ou ficheiro OpenAPI executável.

A identidade digital de titulares do Smart Mail Identity poderá integrar uma versão posterior, sem confundir identidade criptográfica com autorização ou autenticação de equipamento. A etapa seguinte é a formalização da identidade visual global do SMART-MAIL-IoT, seguindo-se a prototipagem da interface.

## 11. Referências

- Materiais de DAM, documento 6, API (consumo REST com Retrofit e Gson).
- Materiais de DAM, documento 8, API com autenticação (autenticação e JWT).
- Regras de Avaliação dos Trabalhos Práticos de DAM, ano letivo 2026/2027.
- Documentação interna SMART-MAIL-IoT, etapas 001 a 006.

A especificação foi elaborada com assistência de IA generativa. A revisão técnica, a implementação e a validação experimental permanecem da responsabilidade da equipa.
