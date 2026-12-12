# Modelo conceptual de dados

Versão 0.1 | 11 de dezembro de 2026 | Preliminar

## 1. Objetivo e âmbito

O modelo conceptual representa os dados necessários ao funcionamento do SMART-MAIL-IoT no âmbito de DAM. A modelação segue a notação entidade-relacionamento de Chen, com cardinalidades de participação mínima e máxima. A definição das tabelas, tipos SQL, chaves estrangeiras, índices e restrições físicas será efetuada na etapa de transformação para o modelo relacional.

A especificação tem como referências os [requisitos 0.2](02-requirements.md), os [casos de uso 0.2](03-use-cases.md) e a [arquitetura](04-architecture.md). A integração com Smart Mail Identity, a atuação física, a identificação postal e a divisão em compartimentos não integram a primeira versão do modelo. A identidade digital permanece associada ao utilizador como extensão P3, nos termos do RF-033 e da RN-012.

## 2. Representação conceptual

O modelo encontra-se dividido em duas vistas complementares para preservar a legibilidade. Utilizador e Dispositivo representam as mesmas entidades em ambas as vistas, não entidades duplicadas. Os diagramas apresentam os atributos identificadores e uma seleção de atributos relevantes. O catálogo da secção 3 complementa a representação gráfica.

### 2.1. Conta, propriedade e autorizações

![Modelo de Chen de conta, propriedade e autorizações](diagrams/chen-accounts-access.svg)

### 2.2. Monitorização, eventos e alertas

![Modelo de Chen de monitorização, eventos e alertas](diagrams/chen-monitoring-alerts.svg)

As duas vistas encontram-se no [ficheiro editável Draw.io](diagrams/data-model.drawio).

Os retângulos representam entidades, os losangos representam relações e as elipses representam atributos. Os atributos identificadores são sublinhados. As cardinalidades junto de cada entidade indicam o número mínimo e máximo de ocorrências da relação em que uma instância pode participar. N representa um número não limitado pelo modelo conceptual. O duplo contorno identifica o Estado do dispositivo como entidade dependente do Dispositivo, sem identificador autónomo. A participação obrigatória é expressa pela cardinalidade (1,1).

## 3. Catálogo de entidades e atributos

Os nomes em inglês constituem propostas de nomenclatura técnica. A indicação de obrigatoriedade descreve a intenção conceptual, não uma definição SQL. Os identificadores são únicos no âmbito indicado. As datas de revogação, consumo e leitura podem estar ausentes enquanto a operação correspondente não tiver ocorrido.

### 3.1. Utilizador (`User`)

Representa uma conta no backend. Os papéis de proprietário e convidado resultam das relações com cada dispositivo, não de um perfil global fixo.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `userId` | Identificador da conta |
| Nome | `name` | Obrigatório |
| E-mail | `email` | Obrigatório, único segundo política de normalização a definir |
| Verificador da palavra-passe | `passwordHash` | Obrigatório, gerado no servidor |
| Data de criação | `createdAt` | Obrigatória |

A confirmação da palavra-passe é um campo transitório do formulário. A eventual representação da administração global e o ciclo de vida da conta serão definidos antes da implementação das operações administrativas, fora do âmbito da interface inicial.

### 3.2. Dispositivo (`Device`)

Representa uma caixa de correio ou um cacifo individual. Um dispositivo pode existir previamente ao processo de associação a uma conta.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `deviceId` | Identificador interno |
| Identificador público | `publicIdentifier` | Único, legível por QR Code ou introdução manual |
| Tipo | `deviceType` | Caixa de correio ou cacifo |
| Nome de apresentação | `name` | Definido na associação, alterável pelo proprietário |
| Localização de instalação | `installationLocation` | Opcional, composta por latitude e longitude |
| Data de registo | `createdAt` | Obrigatória |

O identificador público não é uma credencial. A propriedade é representada pela relação Possui, não por um atributo duplicado no modelo conceptual. A localização poderá ser omitida ou removida e não corresponde ao rastreamento contínuo do utilizador.

### 3.3. Autorização de acesso (`DeviceAccess`)

Representa uma concessão de acesso de um utilizador a um dispositivo. Permite conservar a informação sobre validade e revogação, distinguindo autorizações atuais de anteriores.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `accessId` | Identificador da autorização |
| Data de concessão | `grantedAt` | Obrigatória |
| Data de início | `validFrom` | Obrigatória |
| Data de fim | `validUntil` | Opcional para autorização permanente |
| Data de revogação | `revokedAt` | Opcional |

A autorização encontra-se efetiva quando já se iniciou, não expirou, não foi revogada e o dispositivo mantém a associação que legitimou a concessão. O estado e a modalidade permanente ou temporária podem ser derivados destes dados. A versão inicial não diferencia permissões granulares por compartimento. O backend valida a propriedade em cada operação de gestão. A identificação histórica de quem concedeu a autorização poderá ser acrescentada após definição da política de transferência de propriedade.

### 3.4. Credencial de ativação (`ActivationCredential`)

Representa um comprovativo protegido, de utilização única, que permite iniciar a associação de um dispositivo disponível. Não confere direitos de consulta nem autentica mensagens do equipamento.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `activationCredentialId` | Identificador da credencial |
| Verificador protegido | `credentialVerifier` | Não contém o código em texto simples |
| Data de emissão | `issuedAt` | Obrigatória |
| Data de validade | `expiresAt` | Limite temporal proposto, política a definir |
| Data de consumo | `consumedAt` | Opcional enquanto não consumida |
| Data de revogação | `revokedAt` | Opcional |

O formato do comprovativo, a emissão e a recuperação serão definidos no contrato de API. O consumo e a atribuição de propriedade deverão constituir uma operação atómica. A regeneração de um comprovativo não reutiliza os anteriores.

### 3.5. Credencial do dispositivo (`DeviceCredential`)

Representa o mecanismo de autenticação do simulador ou equipamento perante a API, independente das contas de utilizador. A entidade admite rotação e revogação de credenciais, sem pressupor uma implementação criptográfica específica.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `deviceCredentialId` | Identificador da credencial |
| Material de verificação | `credentialVerifier` | Verificador protegido ou chave pública, conforme mecanismo escolhido |
| Data de emissão | `issuedAt` | Obrigatória |
| Data de validade | `expiresAt` | Opcional, política a definir |
| Data de revogação | `revokedAt` | Opcional |

O backend nunca disponibiliza o material secreto na interface Android. A existência de uma credencial não implica que esteja válida ou que o dispositivo tenha proprietário.

### 3.6. Evento (`MailEvent`)

Representa uma ocorrência comunicada pelo dispositivo ou simulador, preservando a informação histórica. O nome técnico abrange também eventos de porta, bateria e comunicação, não apenas correio.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `eventId` | Identificador interno do evento |
| Identificador de origem | `sourceEventId` | Identificador estável nos reenvios, único por dispositivo |
| Tipo | `eventType` | Classificação de domínio a especificar |
| Data de ocorrência | `occurredAt` | Instante comunicado, sujeito a validação |
| Data de receção | `receivedAt` | Instante registado pelo backend |
| Dados do evento | `eventData` | Informação dependente do tipo, sem formato físico definido nesta fase |

Os dois identificadores permitem distinguir o registo interno do identificador usado para deduplicação no reenvio. A informação de ocorrência e receção deve ser distinguida para não assumir que os relógios estão sincronizados. As contagens de atividade são calculadas a partir de eventos e não representam necessariamente o número de objetos depositados.

### 3.7. Estado do dispositivo (`DeviceState`)

Representa o último estado conhecido de um dispositivo. É uma entidade dependente, identificada pelo dispositivo a que pertence. Não existe estado confirmado antes da primeira comunicação válida. Os atributos podem assumir um estado desconhecido quando a capacidade do equipamento não existe ou ainda não foi observada.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Presença de correspondência | `mailPresent` | Presente, ausente ou desconhecida, quando suportada |
| Presença de encomendas | `parcelPresent` | Presente, ausente ou desconhecida, quando suportada |
| Estado da porta | `doorState` | Aberta, fechada ou desconhecida |
| Nível de bateria | `batteryLevel` | Percentagem validada ou desconhecida |
| Última comunicação válida | `lastSeenAt` | Instante registado pelo servidor |
| Última atualização do estado | `updatedAt` | Instante da atualização da projeção |

A disponibilidade é calculada a partir da última comunicação e de uma política de expiração ainda por definir. Uma falha de ligação não altera automaticamente a presença de objetos nem o estado da porta. O estado corrente não substitui o histórico. A estratégia de atualização perante eventos fora de ordem será definida antes da implementação.

### 3.8. Alerta (`Alert`)

Representa uma informação dirigida a uma conta e relativa a um dispositivo. Um evento pode originar vários alertas para destinatários distintos. Também podem existir alertas sem evento IoT associado, como alterações de autorização ou ausência de comunicação.

| Atributo | Designação técnica | Observação |
|---|---|---|
| Identificador | `alertId` | Identificador do alerta |
| Tipo | `alertType` | Classificação da situação |
| Gravidade | `severity` | Informação, aviso ou criticidade conforme regra definida |
| Data de criação | `createdAt` | Obrigatória |
| Data de leitura | `readAt` | Opcional; ausência indica não lido |

A mensagem pode ser construída a partir do tipo de alerta e dos dados autorizados, evitando duplicar informação privada. A leitura é individual, uma vez que cada alerta pertence a um destinatário. A visibilidade de alertas após revogação deverá ser revista antes da implementação, incluindo a possibilidade de apresentar uma notificação mínima de revogação sem expor o estado ou histórico do dispositivo.

## 4. Relações e cardinalidades

| Relação | Entidade A | Participação A | Entidade B | Participação B | Interpretação |
|---|---|---|---|---|---|
| Possui | Utilizador | (0,N) | Dispositivo | (0,1) | Uma conta pode possuir vários dispositivos; cada dispositivo tem, no máximo, um proprietário atual. |
| Beneficia | Utilizador | (0,N) | Autorização de acesso | (1,1) | Uma conta pode receber várias autorizações; cada autorização pertence a um único beneficiário. |
| Abrange | Dispositivo | (0,N) | Autorização de acesso | (1,1) | Um dispositivo pode ter várias autorizações; cada autorização é relativa a um único dispositivo. |
| Ativa | Dispositivo | (0,N) | Credencial de ativação | (1,1) | Um dispositivo pode ter sucessivas credenciais; cada credencial ativa apenas o dispositivo a que está associada. |
| Autentica | Dispositivo | (0,N) | Credencial do dispositivo | (1,1) | Um dispositivo pode ter credenciais ao longo do tempo; cada credencial pertence a um único dispositivo. |
| Produz | Dispositivo | (0,N) | Evento | (1,1) | Um dispositivo pode produzir vários eventos; cada evento tem uma única origem. |
| Apresenta | Dispositivo | (0,1) | Estado do dispositivo | (1,1) | Um dispositivo pode ainda não ter estado; cada estado pertence a um único dispositivo e não existe de forma independente. |
| Recebe | Utilizador | (0,N) | Alerta | (1,1) | Uma conta pode receber vários alertas; cada alerta tem um único destinatário. |
| Refere-se a | Dispositivo | (0,N) | Alerta | (1,1) | Um dispositivo pode originar vários alertas; cada alerta refere-se a um único dispositivo. |
| Origina | Evento | (0,N) | Alerta | (0,1) | Um evento pode originar vários alertas; um alerta pode existir sem evento IoT associado. |

O modelo de propriedade representa apenas o proprietário atual. A conservação do histórico de associações e a separação da visibilidade de eventos entre proprietários sucessivos permanecem questões em aberto. Antes de permitir nova associação de um dispositivo anteriormente associado, deverá existir uma política explícita que impeça o acesso indevido aos dados anteriores. Até essa decisão, a transferência ou reativação de dispositivos com histórico privado não deverá ser disponibilizada sem salvaguardas. O modelo relacional poderá introduzir uma entidade de período de propriedade se essa política exigir histórico de associações.

## 5. Restrições semânticas e decisões preliminares

| Referência | Restrição |
|---|---|
| RN-001, RN-002 | O proprietário é único por dispositivo; a mesma conta pode ser proprietária num dispositivo e convidada noutro. |
| RN-003 | A associação exige prova de ativação válida; consumo e atribuição de propriedade são indivisíveis. |
| RN-004 a RN-006 | Apenas o proprietário gere autorizações. Não são admitidas autorizações ativas duplicadas para a mesma conta e dispositivo; a validade é verificada no servidor. |
| RN-007 | A remoção da associação não apaga automaticamente eventos. A revogação e o isolamento do histórico devem ser definidos antes de permitir reatribuição. |
| RN-008 | Não persistir confirmação de palavra-passe nem credenciais em texto simples. |
| RN-009 | O par dispositivo e identificador de origem do evento não pode produzir efeitos duplicados. |
| RN-010 | Estado desconhecido e estado desatualizado não significam ausência de correio ou porta fechada. |
| RN-011 | Cada alerta tem destinatário próprio; quando existe evento associado, este pertence ao mesmo dispositivo do alerta. |
| RN-012 | Identidade digital do utilizador é uma extensão P3; não substitui autorização, autenticação da conta ou autenticação do equipamento. |
| RN-013 | Dados do simulador são demonstrativos; a origem e o ambiente de ensaio devem ser identificados na documentação. |

As restrições de unicidade temporal, autorização, consumo de credenciais, ordenação de eventos e consistência entre eventos, estados e alertas não são integralmente expressáveis através de cardinalidades. Serão traduzidas em restrições de integridade e regras transacionais do backend no modelo relacional e na implementação.

## 6. Rastreabilidade

| Entidade ou conjunto | Requisitos | Casos de uso |
|---|---|---|
| Utilizador | RF-001 a RF-004 | UC-01, UC-02, UC-03, UC-05 |
| Dispositivo e propriedade | RF-006 a RF-011 | UC-07, UC-08, UC-12, UC-13 |
| Credencial de ativação | RF-007, RF-008 | UC-08 |
| Autorização de acesso | RF-018 a RF-022 | UC-09, UC-10, UC-11, UC-14 |
| Evento e estado | RF-012 a RF-016, RF-031, RF-032 | UC-09, UC-10, UC-15 |
| Credencial do dispositivo | RF-031, RF-032, RNF-007, RNF-012 | UC-15 |
| Alerta | RF-023, RF-024 | UC-11 |

A informação académica, preferências locais e navegação não requerem necessariamente entidades no PostgreSQL. Os temas e outras preferências não sensíveis serão tratados localmente, conforme o RF-027. As estatísticas são derivadas do histórico. A sessão JWT não implica, por si só, uma entidade persistente; a política de sessão permanece em aberto.

## 7. Validação e evolução

A validação conceptual inclui a análise da criação de uma conta sem dispositivos, associação com comprovativo de uso único, concessão e revogação de acesso, receção de um evento reenviado, criação de alertas para destinatários distintos e ausência de telemetria inicial. A revisão deverá confirmar a coerência das cardinalidades com estes cenários e com as regras de negócio.

O modelo será revisto antes da sua transformação para o modelo relacional. Não existe ainda uma base de dados criada nem foram executados testes de persistência. A política de transferência, os tipos de evento e alerta, a validade de credenciais, a gestão de sessões e os detalhes da integração Java/Python continuam em aberto. Os atributos propostos podem ser refinados sem introduzir alterações indevidas aos requisitos essenciais.
