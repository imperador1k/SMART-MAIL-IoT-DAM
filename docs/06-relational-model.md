# Modelo relacional de dados

Versão 0.1 | 12 de dezembro de 2026 | Preliminar

## 1. Objetivo e âmbito

O modelo relacional traduz o [modelo conceptual de Chen](05-data-model.md) para uma estrutura de dados adequada ao PostgreSQL. Mantêm-se as oito entidades e as relações previstas para DAM. A especificação define a estrutura lógica, os domínios, as restrições de integridade e as operações que necessitam de controlo transacional no backend. Os tipos apresentados constituem uma proposta de implementação, não um esquema já criado ou executado.

A modelação tem como referência os [requisitos](02-requirements.md), os [casos de uso](03-use-cases.md), a [arquitetura](04-architecture.md) e a [síntese das regras de avaliação](references/dam-assessment-rules.md). O serviço Java de identidade digital dos utilizadores, a abertura física e os compartimentos independentes permanecem fora deste núcleo. A persistência local Android não integra o esquema PostgreSQL.

## 2. Transformação do modelo conceptual

| Relação conceptual | Representação relacional |
|---|---|
| Possui | `devices.owner_id` admite ausência de proprietário e referencia `users.user_id`. |
| Beneficia e Abrange | `device_accesses` referencia o utilizador beneficiário e o dispositivo. |
| Ativa | `activation_credentials.device_id` referencia o dispositivo. |
| Autentica | `device_credentials.device_id` referencia o dispositivo. |
| Produz | `mail_events.device_id` referencia o dispositivo. |
| Apresenta | `device_states.device_id` é simultaneamente PK e FK. |
| Recebe | `alerts.user_id` referencia o destinatário. |
| Refere-se a | `alerts.device_id` referencia o dispositivo. |
| Origina | Associação opcional de `alerts` a `mail_events`, com validação conjunta do dispositivo e do evento. |

A propriedade atual mantém cardinalidade máxima de um proprietário por dispositivo. A relação de acesso admite várias autorizações históricas para cada par utilizador/dispositivo. A localização composta é decomposta em latitude e longitude. Não se cria uma tabela para os papéis de proprietário e convidado, dado que são determinados pelas relações com cada dispositivo.

## 3. Representação gráfica

![Modelo relacional de contas e autorizações](diagrams/relational-accounts-access.svg)

![Modelo relacional de monitorização e alertas](diagrams/relational-monitoring-alerts.svg)

As duas vistas complementares encontram-se no [ficheiro editável Draw.io](diagrams/relational-model.drawio). As setas seguem a direção FK para PK ou chave única referenciada. As cardinalidades são apresentadas na secção 2 e no modelo de Chen. As tabelas `users` e `devices` repetidas nas vistas representam as mesmas relações lógicas.

## 4. Dicionário de dados

PK identifica uma chave primária, FK uma chave estrangeira, UQ uma restrição de unicidade e NN um atributo obrigatório. NULL indica que a ausência de valor é permitida. Os identificadores UUID são gerados no backend ou na base de dados, por mecanismo a definir na implementação. Os instantes são representados por `timestamptz` e a apresentação local fica a cargo da aplicação. Os tipos textuais serão limitados por validações de domínio e comprimento a especificar no contrato REST.

### 4.1. `users`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `user_id` | `uuid` | PK |
| `name` | `text` | NN |
| `email` | `text` | NN, UQ |
| `password_hash` | `text` | NN |
| `created_at` | `timestamptz` | NN |

A normalização de e-mail será consistente no registo e na autenticação. Propõe-se persistir o endereço canónico, com unicidade na base de dados; a política concreta será definida no contrato. O verificador da palavra-passe nunca é devolvido à aplicação. Não se armazena a confirmação da palavra-passe.

### 4.2. `devices`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `device_id` | `uuid` | PK |
| `public_identifier` | `text` | NN, UQ |
| `device_type` | `text` | NN |
| `name` | `text` | NULL |
| `latitude` | `double precision` | NULL |
| `longitude` | `double precision` | NULL |
| `created_at` | `timestamptz` | NN |
| `owner_id` | `uuid` | FK, NULL |
| `retired_at` | `timestamptz` | NULL |

O identificador público é único e não constitui segredo. O nome é obrigatório após associação e pode estar ausente no provisionamento inicial. Latitude e longitude são ambas nulas ou ambas preenchidas, dentro dos intervalos de -90 a 90 e -180 a 180. O atributo adicional `retired_at` é uma proposta de refinamento para impedir a reatribuição de dispositivos removidos enquanto não existir uma política de transferência segura. Quando preenchido, o dispositivo não possui proprietário e não pode ser reclamado novamente.

### 4.3. `device_accesses`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `access_id` | `uuid` | PK |
| `user_id` | `uuid` | FK, NN |
| `device_id` | `uuid` | FK, NN |
| `granted_at` | `timestamptz` | NN |
| `valid_from` | `timestamptz` | NN |
| `valid_until` | `timestamptz` | NULL |
| `revoked_at` | `timestamptz` | NULL |

O beneficiário e o dispositivo são obrigatórios. A data de início não antecede a concessão, segundo a política inicial proposta; a data de fim, quando presente, é posterior ao início. Revogação não antecede a concessão. Propõe-se um índice único parcial sobre o par dispositivo/utilizador para autorizações ainda não revogadas. Uma autorização expirada pode ser renovada por edição ou explicitamente encerrada antes de uma nova concessão. A escolha de não admitir vários períodos futuros simultâneos simplifica a primeira versão.

### 4.4. `activation_credentials`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `activation_credential_id` | `uuid` | PK |
| `device_id` | `uuid` | FK, NN |
| `credential_verifier` | `text` | NN |
| `issued_at` | `timestamptz` | NN |
| `expires_at` | `timestamptz` | NN |
| `consumed_at` | `timestamptz` | NULL |
| `revoked_at` | `timestamptz` | NULL |

O verificador protegido não contém o segredo de ativação em texto simples. A validade termina após a emissão. Consumo e revogação não antecedem a emissão. Não se aceita uma credencial expirada, consumida ou revogada. O processo de associação consome o comprovativo e atribui a propriedade na mesma transação.

### 4.5. `device_credentials`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `device_credential_id` | `uuid` | PK |
| `device_id` | `uuid` | FK, NN |
| `credential_verifier` | `text` | NN |
| `issued_at` | `timestamptz` | NN |
| `expires_at` | `timestamptz` | NULL |
| `revoked_at` | `timestamptz` | NULL |

A identificação e a autenticação do dispositivo são independentes das contas. O material de verificação pode representar um verificador protegido de segredo ou uma chave pública, dependendo da estratégia a definir. Não se armazena uma chave privada do equipamento no backend. A validade, quando definida, termina após a emissão; a revogação não antecede a emissão.

### 4.6. `mail_events`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `event_id` | `uuid` | PK |
| `device_id` | `uuid` | FK, NN |
| `source_event_id` | `text` | NN |
| `event_type` | `text` | NN |
| `occurred_at` | `timestamptz` | NN |
| `received_at` | `timestamptz` | NN |
| `event_data` | `jsonb` | NN |

A combinação de `device_id` e `source_event_id` é única. A combinação de `device_id` e `event_id` também será declarada única para suportar a referência composta de `alerts`. `event_data` representa um objeto JSON com estrutura validada por tipo de evento, sem substituir as relações explícitas. A data de ocorrência é fornecida pelo equipamento e a de receção é atribuída pelo servidor. O backend valida a plausibilidade temporal sem pressupor relógios sincronizados.

### 4.7. `device_states`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `device_id` | `uuid` | PK, FK |
| `mail_present` | `boolean` | NULL |
| `parcel_present` | `boolean` | NULL |
| `door_state` | `text` | NULL |
| `battery_level` | `smallint` | NULL |
| `last_seen_at` | `timestamptz` | NN |
| `updated_at` | `timestamptz` | NN |

Existe no máximo uma linha por dispositivo. A inexistência da linha indica ausência de estado conhecido. Valores nulos de sensores representam ausência de observação ou capacidade. A porta admite os valores de domínio aberta e fechada, ou NULL para desconhecida. A bateria, quando conhecida, situa-se entre 0 e 100. A ligação é derivada de `last_seen_at`, não persistida como um segundo estado independente. A ordenação de eventos e a estratégia de atualização por campo ainda carecem de especificação.

### 4.8. `alerts`

| Atributo | Tipo proposto | Restrição |
|---|---|---|
| `alert_id` | `uuid` | PK |
| `user_id` | `uuid` | FK, NN |
| `device_id` | `uuid` | FK, NN |
| `event_id` | `uuid` | FK composta, NULL |
| `alert_type` | `text` | NN |
| `severity` | `text` | NN |
| `created_at` | `timestamptz` | NN |
| `read_at` | `timestamptz` | NULL |

O destinatário e dispositivo são obrigatórios. Quando `event_id` não é nulo, a FK composta (`device_id`, `event_id`) referencia o par único de `mail_events` do mesmo dispositivo. Quando é nulo, mantém-se a FK direta para `devices`. A gravidade pertence a um domínio de informação, aviso ou criticidade. `read_at`, quando preenchido, não antecede a criação. A leitura é individual; a autorização é verificada novamente ao consultar o alerta.

## 5. Integridade referencial e restrições adicionais

| Origem | Destino | Cardinalidade por linha de origem |
|---|---|---|
| `devices.owner_id` | `users.user_id` | 0 ou 1 |
| `device_accesses.user_id` | `users.user_id` | 1 |
| `device_accesses.device_id` | `devices.device_id` | 1 |
| `activation_credentials.device_id` | `devices.device_id` | 1 |
| `device_credentials.device_id` | `devices.device_id` | 1 |
| `mail_events.device_id` | `devices.device_id` | 1 |
| `device_states.device_id` | `devices.device_id` | 1 |
| `alerts.user_id` | `users.user_id` | 1 |
| `alerts.device_id` | `devices.device_id` | 1 |
| `alerts.(device_id, event_id)` | `mail_events.(device_id, event_id)` | 0 ou 1 evento |

A chave composta dos alertas utiliza a semântica de correspondência simples, permitindo `event_id` nulo. Não se propõe eliminação física automática em cascata das contas, dispositivos ou eventos. A integridade referencial deverá impedir eliminações que deixem dados órfãos. Uma política de retenção e eliminação de dados pessoais será definida antes de disponibilizar operações de eliminação definitiva de contas.

### 5.1. Remoção e transferência de propriedade

Propõe-se, para o âmbito inicial, distinguir a remoção da associação da transferência efetiva de propriedade. A remoção será uma operação transacional que revoga autorizações e credenciais de ativação e autenticação ainda válidas, retira o proprietário e preenche `retired_at`. As consultas protegidas deixam de estar disponíveis aos anteriores titulares e convidados, e o histórico permanece preservado no servidor. A retirada de propriedade não permite nova associação nesta versão. Este refinamento é preliminar e deverá ser conciliado com a RN-007, que já remete a reatribuição para um novo processo autorizado e uma política de visibilidade histórica. Não se pretende introduzir uma impossibilidade de transferência no projeto final; uma futura versão poderá modelar períodos de propriedade e uma política de retenção e migração de dados. A alteração deverá ser refletida no modelo conceptual e requisitos após revisão.

### 5.2. Regras transacionais

| Operação | Garantia prevista |
|---|---|
| Associação | Bloquear a linha do dispositivo durante a transação, validar disponibilidade e comprovativo e consumir a credencial atomicamente com a atribuição. |
| Gestão de acessos | Validar propriedade e estado do dispositivo na mesma transação, impedir duplicações e não conceder autorização de convidado ao próprio proprietário. |
| Revogação e remoção | Serializar operações de gestão pelo dispositivo, revogar acessos e impedir novos pedidos autorizados após a confirmação. |
| Ingestão de eventos | Autenticar o equipamento, validar a informação, deduplicar por dispositivo e identificador de origem, persistir evento, estado e alertas na mesma transação quando aplicável. Um reenvio com dados diferentes para o mesmo identificador constitui conflito, não uma atualização silenciosa. |
| Atualização de estado | Não substituir observações atuais por eventos atrasados. A política de sequência e observações parciais será definida no contrato REST antes da implementação. |
| Alertas | Criar alertas para destinatários autorizados e validar novamente a permissão nas consultas. A leitura é limitada ao respetivo destinatário. A eventual notificação mínima de revogação será definida separadamente. |

A verificação de validade temporal depende do instante da operação e não deve ser reduzida a uma restrição estática de tabela. A base de dados protege a estrutura; o backend protege as operações e aplica a autorização por recurso. JWT não substitui estas verificações.

## 6. Normalização

A primeira forma normal é favorecida pela separação das listas de dispositivos, autorizações, credenciais, eventos e alertas em relações próprias e pela decomposição da localização em coordenadas escalares. O JSON dos eventos é uma decisão deliberada para transportar dados variáveis por tipo, não uma lista de entidades relacionais; a estrutura e as validações serão definidas no contrato. Uma análise estritamente relacional poderá exigir atributos tipados adicionais caso o conteúdo passe a suportar consultas ou dependências próprias.

A segunda forma normal é favorecida pela utilização de identificadores simples e pela ausência de dependências parciais conhecidas nas chaves candidatas propostas. A terceira forma normal é procurada mantendo dados de conta em `users`, características do dispositivo em `devices` e dados de eventos, autorizações e alertas nas respetivas relações. Não se repetem nome ou e-mail do proprietário nas tabelas dependentes, nem se persistem estatísticas ou a modalidade de autorização quando deriváveis.

Existem duas opções explícitas que exigem cuidado. `device_states` é uma projeção operacional do último estado, que pode repetir informação observada em eventos, e requer atualização consistente. Em `alerts`, `device_id` é conservado mesmo na presença de `event_id`, para permitir alertas sem evento; a dependência entre ambos nos alertas associados é protegida pela FK composta. Trata-se de uma redundância condicionada, não de uma demonstração de 3FN estrita para todos os estados. Não se afirma a normalização formal de dados JSON ainda não especificados. A modelação poderá ser refinada se a análise de dependências o justificar.

## 7. Índices propostos

Além dos índices associados às chaves e restrições únicas, prevê-se avaliar índices sobre `devices.owner_id`, autorizações por beneficiário e dispositivo, credenciais por dispositivo, eventos por dispositivo e instante de ocorrência, e alertas por destinatário e data de criação. Os filtros de histórico por tipo e data serão considerados na escolha da ordem das colunas. A adequação dos índices dependerá das consultas e dos dados de ensaio. Não foram efetuadas medições de desempenho.

## 8. Rastreabilidade e validação prevista

| Regra ou requisito | Estrutura e verificação a realizar posteriormente |
|---|---|
| RF-001, RN-008 | Unicidade de e-mail e ausência da confirmação de palavra-passe nos dados persistidos. |
| RF-006 a RF-011, RN-001 a RN-003 e RN-007 | Conta sem dispositivos, associação única, coordenadas opcionais e remoção sem exposição de histórico. |
| RF-018 a RF-022, RN-004 a RN-006 | Concessão, expiração, edição, revogação e tentativa de acesso não autorizado. |
| RF-012 a RF-016, RF-031, RF-032, RN-009 e RN-010 | Estado inicialmente desconhecido, deduplicação, eventos atrasados e filtros de histórico. |
| RF-023, RF-024, RN-011 | Alertas para destinatários distintos, leitura individual e rejeição de evento de outro dispositivo. |
| RF-033, RN-012 | Identidade digital do utilizador fora do esquema essencial de DAM. |

A persistência local de preferências (RF-027) é independente do PostgreSQL. As notificações push, a sessão persistente, a integração Java e as tabelas administrativas não são pressupostas pelo modelo inicial.

## 9. Estado e próximos passos

A estrutura proposta mantém as oito entidades do modelo de Chen e acrescenta um atributo de ciclo de vida ao dispositivo, sujeito a revisão. A aprovação da política de remoção, a especificação dos domínios dos eventos e alertas, a ordenação de telemetria, a validade das credenciais, as sessões e a retenção de dados continuam pendentes. Não foram criadas tabelas, executadas migrações SQL ou realizados testes de persistência. A etapa seguinte é a definição do contrato da API REST. A identidade visual global do projeto será discutida antes da sua concretização.
