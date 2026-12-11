# Casos de uso

Versão 0.2 | 11 de dezembro de 2026 | Preliminar

## 1. Âmbito

Este documento modela a utilização do SMART-MAIL-IoT no âmbito de DAM e das componentes de suporte necessárias à demonstração. Tem como referência a [especificação de requisitos](02-requirements.md), versão 0.2, e a visão do projeto. Não descreve funcionalidades implementadas.

A fronteira do sistema inclui a aplicação Android e o backend. O simulador IoT é um interveniente externo que comunica com o backend. A base de dados é interna ao sistema e não constitui um ator. O administrador global não terá uma interface Android nesta fase. O serviço de identidades Java, a abertura física e os operadores postais pertencem a uma evolução condicionada do projeto final.

## 2. Atores

| Ator | Responsabilidade |
|---|---|
| Visitante | Criar conta, iniciar sessão e consultar informação académica. |
| Utilizador autenticado | Gerir a sua sessão e preferências, consultar os dispositivos autorizados e iniciar a associação de um dispositivo disponível. |
| Proprietário | Gerir os dispositivos de que é titular e as autorizações concedidas. |
| Convidado | Consultar os recursos de um dispositivo dentro da autorização concedida. |
| Dispositivo IoT ou simulador | Enviar eventos e estados identificados e autenticados ao backend. |
| Administrador do sistema | Gerir operacionalmente o backend, fora da interface Android inicial. Os fluxos de administração serão definidos quando necessários. |

Proprietário e convidado são papéis relativos ao dispositivo, não categorias mutuamente exclusivas de conta. Um utilizador autenticado sem dispositivos pode iniciar uma associação. Não existe acesso administrativo indiscriminado aos dados pessoais.

## 3. Diagramas

O modelo é apresentado em duas vistas do mesmo sistema, para preservar a legibilidade. A primeira representa a conta e a navegação; a segunda representa a monitorização, a gestão de dispositivos e o envio de eventos. As associações indicam participação nos casos de uso, não sequência temporal. As pré-condições de autenticação e autorização são descritas textualmente, sem utilização artificial de relações «include» ou «extend». Os casos P3 não são apresentados como funcionalidades comprometidas para DAM.

- [Conta e utilização geral](diagrams/use-cases-account.svg)
- [Dispositivos e eventos](diagrams/use-cases-devices.svg)
- [Fonte editável em Draw.io, com duas páginas](diagrams/use-case-diagram.drawio)

## 4. Catálogo e rastreabilidade

| ID | Caso de uso | Ator principal | Requisitos |
|---|---|---|---|
| UC-01 | Criar conta | Visitante | RF-001 |
| UC-02 | Iniciar sessão | Visitante | RF-002 |
| UC-03 | Terminar sessão | Utilizador autenticado | RF-003 |
| UC-04 | Consultar informação académica | Visitante ou utilizador autenticado | RF-030 |
| UC-05 | Gerir perfil e preferências | Utilizador autenticado | RF-004, RF-027, RF-028 |
| UC-06 | Consultar guia de utilização | Utilizador autenticado | RF-029 |
| UC-07 | Consultar dispositivos | Utilizador autenticado | RF-006, RF-026 |
| UC-08 | Associar dispositivo | Utilizador autenticado | RF-007, RF-008, RF-009, RF-010 |
| UC-09 | Consultar estado | Proprietário ou convidado autorizado | RF-012, RF-013, RF-022 |
| UC-10 | Consultar histórico e estatísticas | Proprietário ou convidado autorizado | RF-014, RF-015, RF-016, RF-022 |
| UC-11 | Consultar alertas | Proprietário ou convidado autorizado | RF-023, RF-024 |
| UC-12 | Editar dispositivo | Proprietário | RF-009, RF-010 |
| UC-13 | Remover associação | Proprietário | RF-011 |
| UC-14 | Gerir autorizações | Proprietário | RF-018 a RF-022 |
| UC-15 | Enviar evento ou estado | Dispositivo IoT ou simulador | RF-031, RF-032 |

RF-032 é transversal aos casos que comunicam com a API. RF-026 também se aplica à navegação geral. RF-005, RF-017, RF-025 e RF-033 a RF-035 são evoluções condicionadas, a modelar se forem selecionadas para implementação. Os RNF e as regras de negócio mantêm-se aplicáveis.

## 5. Descrição dos casos principais

### UC-01 | Criar conta

**Pré-condições.** O visitante não tem uma sessão iniciada.

**Fluxo principal.** O visitante abre o formulário, introduz o nome, o e-mail, a palavra-passe e a respetiva confirmação. A aplicação valida os campos e envia o pedido à API. O servidor valida os dados e a unicidade do e-mail, cria a conta e devolve a confirmação. O visitante pode iniciar sessão.

**Alternativas.** Campos inválidos ou palavras-passe diferentes impedem o envio. Um e-mail duplicado ou uma falha de comunicação não cria uma conta adicional. A aplicação comunica o resultado de forma adequada.

**Pós-condição.** A conta existe e não tem dispositivos associados por omissão.

### UC-02 | Iniciar sessão

**Pré-condições.** Existe uma conta registada.

**Fluxo principal.** O visitante introduz o e-mail e a palavra-passe. A aplicação valida os campos, envia as credenciais por HTTPS e recebe uma sessão válida, prevista através de JWT. A aplicação apresenta a área pessoal e consulta os dispositivos autorizados.

**Alternativas.** Credenciais inválidas, sessão expirada ou serviço indisponível não permitem acesso indevido. A estratégia de renovação e armazenamento seguro da sessão será definida na arquitetura.

**Pós-condição.** Existe uma sessão válida ou o visitante permanece na área pública.

### UC-08 | Associar dispositivo

**Pré-condições.** Sessão válida e dispositivo previamente provisionado, com comprovativo de ativação disponível.

**Fluxo principal.** O utilizador seleciona a associação, lê o QR Code com a câmara ou introduz os dados manualmente. A aplicação obtém o identificador e o comprovativo de ativação, solicita o nome do dispositivo e, opcionalmente, a localização. O backend valida a autorização e a disponibilidade, consome o comprovativo atomicamente e associa o dispositivo à conta. A lista é atualizada.

**Alternativas.** Código inválido, utilizado ou dispositivo já associado são rejeitados. Se a câmara não estiver autorizada, existe introdução manual. A recusa de GPS não impede a associação. Uma falha de comunicação não é apresentada como sucesso; nova consulta permite confirmar o estado real.

**Pós-condição.** O utilizador torna-se proprietário do dispositivo se a associação for aceite. O formato exato do QR e a distribuição do comprovativo são decisões por especificar.

### UC-09 | Consultar estado

**Pré-condições.** Sessão válida e propriedade ou autorização de consulta efetiva.

**Fluxo principal.** O utilizador seleciona um dispositivo. O backend verifica as permissões e devolve o último estado conhecido e a data da comunicação. A aplicação apresenta apenas grandezas e capacidades suportadas pelo dispositivo. O utilizador pode atualizar os dados.

**Alternativas.** Dispositivo indisponível ou dados ausentes são identificados como desconhecidos ou desatualizados. Autorização expirada ou revogada impede novas consultas protegidas. A cache, se implementada, terá política própria de expiração e isolamento.

**Pós-condição.** O estado é apresentado sem modificar o dispositivo.

### UC-10 | Consultar histórico e estatísticas

**Pré-condições.** Sessão válida e autorização para o dispositivo.

**Fluxo principal.** O utilizador abre o histórico, seleciona os filtros por dispositivo, data ou tipo e consulta os eventos devolvidos pela API. Quando disponíveis, as estatísticas contam eventos observados no período.

**Alternativas.** Intervalo inválido é rejeitado. Uma lista vazia é distinguida de erro de rede. Não se infere o número de cartas a partir de uma deteção binária.

**Pós-condição.** São apresentados os eventos autorizados, sem os alterar.

### UC-14 | Gerir autorizações

**Pré-condições.** Sessão válida e propriedade do dispositivo confirmada pelo backend.

**Fluxo principal.** O proprietário consulta as autorizações, identifica um utilizador registado por e-mail e escolhe acesso permanente ou temporário. O servidor valida o destinatário, a ausência de duplicação e a validade temporal. O proprietário pode editar a validade ou revogar a autorização existente, mediante confirmação na revogação.

**Alternativas.** E-mail inexistente, autorização duplicada, data inválida ou pedido de não proprietário são rejeitados. Cancelar uma revogação mantém a autorização. A expiração é determinada pelo servidor.

**Pós-condição.** A autorização concedida permite consulta nos limites definidos. A revogação ou expiração impede novas operações protegidas. A autorização não corresponde a permissão de abertura física.

### UC-13 | Remover associação

**Pré-condições.** Sessão válida e propriedade confirmada.

**Fluxo principal proposto.** O proprietário seleciona a remoção, recebe uma confirmação com as consequências e confirma. O servidor valida o pedido e aplica a política de remoção definida na RN-007.

**Alternativas.** Cancelar não altera os dados. Pedidos não autorizados são rejeitados. Falhas de rede exigem confirmação do estado real.

**Pós-condição proposta.** A associação é removida e as autorizações afetadas deixam de permitir acesso. Os eventos não são automaticamente apagados. A política de transferência, retenção e visibilidade histórica permanece em aberto e deverá ser aprovada antes da implementação.

### UC-15 | Enviar evento ou estado

**Pré-condições.** Existe um dispositivo provisionado e o simulador possui credenciais próprias de teste.

**Fluxo principal.** O operador do simulador seleciona um evento em consola. O simulador envia-o à API com identificação do dispositivo e do evento. O backend autentica a origem, valida os dados, evita duplicações, persiste o evento e atualiza o estado quando aplicável. As regras de alerta são avaliadas e os destinatários autorizados poderão consultar o resultado na aplicação.

**Alternativas.** Credenciais inválidas e eventos malformados são recusados. Reenvios do mesmo evento não criam duplicados. A política de ordenação de eventos e recuperação de comunicação será definida na arquitetura e no contrato da API.

**Pós-condição.** Um evento aceite fica consultável pelos utilizadores autorizados. Os dados simulados não são medições físicas.

## 6. Evolução do projeto final

A integração futura com o Smart Mail Identity deverá privilegiar as identidades digitais dos utilizadores, em coerência com a prova de conceito Java desenvolvida em Computação Distribuída. A consulta do estado de registo no perfil corresponde ao RF-033, de prioridade P3. A criação e associação de identidades serão especificadas quando existir uma interface de integração e uma política de gestão de chaves. Esta alteração não modifica os quinze casos de uso do âmbito inicial nem as duas vistas UML.

As ideias exploratórias anteriores incluem compartimentos distintos para cartas e encomendas, leitura de códigos postais, acesso temporário por QR Code, fecho eletrónico, diagnóstico local e telemetria energética. Estas hipóteses serão reavaliadas no projeto final e não alteram a especificação inicial de DAM. A identificação de um objeto, a autorização de abertura e a confirmação de uma entrega são operações distintas. Um evento de sensor não comprova, por si só, a identidade do objeto ou a entrega postal legalmente reconhecida.

## 7. Validação

A validação documental incidirá sobre a correspondência entre os casos de uso e os requisitos, os limites de cada papel e a política de remoção. Os diagramas não representam código existente nem resultados de execução.
