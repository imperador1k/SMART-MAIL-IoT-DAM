# Especificação de requisitos

Versão 0.2 | 11 de dezembro de 2026 | Preliminar

## 1. Finalidade e âmbito

Este documento especifica os requisitos iniciais da aplicação SMART-MAIL-IoT, desenvolvida no âmbito de Desenvolvimento de Aplicações Móveis (DAM), e das componentes de suporte necessárias à sua demonstração. Complementa a [visão do projeto](01-project-vision.md). Estabelece a especificação preliminar do sistema, sem pressupor a implementação das funcionalidades descritas.

A aplicação destina-se a particulares e permite gerir caixas de correio e pequenos cacifos inteligentes. Durante DAM, a comunicação com os dispositivos poderá ser demonstrada através de um simulador em consola que comunica efetivamente com a API. A integração física, as notificações push e o serviço experimental de identidades digitais pertencem à evolução do projeto final, salvo decisão fundamentada de antecipar alguma funcionalidade.

## 2. Intervenientes

| Interveniente | Responsabilidade |
|---|---|
| Visitante | Consultar a informação académica, criar conta e iniciar sessão. |
| Proprietário | Gerir os seus dispositivos e conceder ou revogar acessos. |
| Convidado | Consultar os recursos de um dispositivo para os quais possui autorização válida. |
| Administrador do sistema | Efetuar operações de administração do backend, fora da interface Android inicial. |
| Dispositivo IoT ou simulador | Enviar eventos e estados através de uma interface autenticada. |

Proprietário e convidado são papéis relativos a cada dispositivo. A mesma conta pode desempenhar ambos em dispositivos diferentes. A administração global é uma responsabilidade distinta e não implica acesso indiscriminado aos dados pessoais.

## 3. Prioridades e critérios de aceitação

- **P1** | requisito essencial à coerência do produto e/ou ao cumprimento das regras de DAM.
- **P2** | funcionalidade prevista para DAM após consolidação dos requisitos P1.
- **P3** | evolução condicionada à viabilidade técnica e ao prazo, podendo transitar para o projeto final.

Os critérios de aceitação descrevem condições verificáveis. Todos os requisitos estão inicialmente por implementar ou por validar. A prioridade definida pela equipa não representa uma ponderação oficial da avaliação.

## 4. Requisitos funcionais

### 4.1. Conta e autenticação

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-001 | Permitir a criação de uma conta com nome, e-mail, palavra-passe e confirmação. | P1 | Dados válidos criam uma única conta; campos inválidos, palavras-passe diferentes e e-mails já utilizados são tratados sem criar contas duplicadas. |
| RF-002 | Permitir a autenticação através de e-mail e palavra-passe, recorrendo à API. | P1 | Credenciais válidas permitem iniciar sessão; credenciais inválidas não concedem acesso e originam uma mensagem adequada. |
| RF-003 | Permitir terminar a sessão. | P1 | O utilizador regressa à área pública; os dados locais de sessão e os dados privados em cache são removidos ou tornam-se inacessíveis. |
| RF-004 | Permitir consultar e alterar o nome associado à conta. | P2 | O nome válido é atualizado através da API; valores inválidos não são persistidos. |
| RF-005 | Permitir manter uma sessão e protegê-la através de biometria, se viável. | P3 | A biometria desbloqueia apenas uma sessão válida; o utilizador pode recorrer ao mecanismo normal de autenticação quando necessário. |

### 4.2. Gestão de dispositivos

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-006 | Apresentar os dispositivos próprios e aqueles para os quais o utilizador possui autorização. | P1 | Uma conta nova apresenta um estado vazio com opção de associação; uma conta com dispositivos apresenta apenas os recursos autorizados. |
| RF-007 | Permitir identificar um dispositivo através da leitura de QR Code com a câmara. | P1 | Um código válido inicia a associação; códigos inválidos e recusa da permissão da câmara são tratados; existe alternativa de introdução manual. |
| RF-008 | Permitir associar um dispositivo mediante validação no servidor de um comprovativo de ativação. | P1 | Um comprovativo válido, não utilizado e relativo a um dispositivo disponível permite a associação; um identificador público, por si só, não a permite. |
| RF-009 | Permitir atribuir e alterar o nome de um dispositivo próprio. | P1 | Um nome válido é persistido e apresentado após nova consulta; dados inválidos e pedidos de utilizadores não autorizados são rejeitados. |
| RF-010 | Permitir registar a localização de instalação por GPS, com consentimento do utilizador. | P2 | Quando a permissão é concedida e existe localização disponível, as coordenadas podem ser associadas ao dispositivo; a recusa não impede a monitorização. |
| RF-011 | Permitir remover a associação de um dispositivo próprio, mediante confirmação. | P1 | Cancelar mantém a associação; confirmar produz o efeito definido nas regras de negócio, após validação no servidor. |

### 4.3. Monitorização e histórico

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-012 | Apresentar o estado de cada dispositivo, incluindo presença de correio ou encomendas quando suportada, porta, bateria, ligação e última comunicação. | P1 | Após um evento válido do simulador, uma nova consulta apresenta o estado correspondente; informação indisponível não é apresentada como conhecida. |
| RF-013 | Permitir atualizar os dados apresentados através da API. | P1 | A consulta apresenta os dados atuais disponíveis; falhas de rede são comunicadas e não simulam sucesso. |
| RF-014 | Apresentar o histórico cronológico dos eventos dos dispositivos autorizados. | P1 | Os eventos recebidos são apresentados com tipo, dispositivo e data/hora; não são apresentados eventos de dispositivos sem autorização. |
| RF-015 | Permitir filtrar o histórico por dispositivo, intervalo de datas e tipo de evento. | P1 | Cada filtro, isolado ou combinado, devolve apenas eventos correspondentes; a aplicação trata listas vazias e datas inválidas. |
| RF-016 | Apresentar estatísticas simples da atividade dos dispositivos. | P2 | As contagens de eventos de entrega e abertura coincidem com os eventos do período selecionado, sem inferir a quantidade de objetos a partir de sensores binários. |
| RF-017 | Permitir consultar uma cópia local dos últimos estados e do histórico previamente obtido. | P3 | A informação guardada é identificada como desatualizada quando não existe rede; a cache é isolada por conta e não permite novas operações protegidas offline. |

### 4.4. Gestão de acessos

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-018 | Permitir ao proprietário consultar as autorizações do seu dispositivo. | P1 | São apresentados os convidados, o tipo de autorização, a validade e o estado; terceiros não autorizados não podem consultar esta gestão. |
| RF-019 | Permitir conceder acesso a um utilizador registado através do e-mail, de forma permanente ou temporária. | P1 | Uma autorização válida permite ao convidado consultar o dispositivo; e-mails inexistentes, duplicações e datas inválidas são tratados. |
| RF-020 | Permitir alterar a validade de uma autorização existente. | P1 | A alteração válida é persistida e aplicada pelo servidor; uma data inválida não altera a autorização. |
| RF-021 | Permitir revogar uma autorização mediante confirmação. | P1 | Cancelar mantém a autorização; confirmar impede novas consultas protegidas pelo convidado. |
| RF-022 | Restringir os recursos disponíveis ao convidado às suas permissões efetivas. | P1 | O convidado autorizado consulta estado, histórico e alertas pertinentes; não consegue conceder acessos, remover ou editar o dispositivo. Pedidos diretos à API também são rejeitados. |

### 4.5. Alertas

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-023 | Apresentar alertas na aplicação relativos a eventos e situações anómalas identificáveis. | P1 | Um evento que satisfaz uma regra de alerta origina informação consultável pelos destinatários autorizados. |
| RF-024 | Permitir distinguir alertas lidos e não lidos. | P2 | Ao marcar um alerta como lido, o estado é atualizado apenas para o destinatário respetivo e mantém-se após nova consulta. |
| RF-025 | Disponibilizar notificações push, mediante validação da infraestrutura e das regras académicas. | P3 | A entrega de uma notificação é demonstrada nas condições previstas e as limitações de entrega são documentadas. Não é condição de conclusão do âmbito inicial de DAM. |

Tipos de alerta previstos para a primeira versão: nova correspondência ou encomenda quando suportada, concessão e revogação de acesso, bateria fraca, ausência de comunicação e porta aberta durante um período excessivo. Possíveis aberturas não autorizadas e tentativas de violação apenas serão sinalizadas quando existirem dados e regras de deteção suficientes. Os limiares e destinatários concretos serão definidos antes da implementação.

### 4.6. Interface, persistência e informação académica

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-026 | Permitir navegar entre Início, Histórico, Alertas e Perfil. | P1 | Cada opção apresenta a área correspondente, sem perder indevidamente o estado da navegação. |
| RF-027 | Guardar localmente preferências não sensíveis, recorrendo inicialmente a SharedPreferences. | P1 | A preferência selecionada permanece após fechar e reabrir a aplicação. |
| RF-028 | Disponibilizar temas claro, escuro e sistema. | P2 | A escolha altera o tema e permanece após reinício; os textos e controlos continuam legíveis. |
| RF-029 | Disponibilizar um guia inicial de utilização e instalação. | P2 | O utilizador pode consultar instruções de associação e ignorar o guia sem ficar impedido de utilizar a aplicação. |
| RF-030 | Disponibilizar uma secção de informação académica acessível a partir do ecrã inicial, inclusive antes da autenticação. | P1 | A secção apresenta curso, UC, ano letivo, número, nome e fotografia de ambos os autores, bibliotecas, frameworks, código de terceiros e respetivas origens, conforme as regras de DAM. |

### 4.7. Componentes de suporte e evolução

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RF-031 | Disponibilizar um simulador IoT em consola que envie estados e eventos à API. | P1 | Uma operação efetuada na consola produz um evento persistido pelo backend e consultável na aplicação, sem alteração manual dos dados na interface Android. |
| RF-032 | Disponibilizar uma API REST para as operações previstas e persistir os dados relevantes no PostgreSQL. | P1 | As operações essenciais funcionam com dados realistas e persistentes; respostas inválidas e falhas são tratadas. |
| RF-033 | Consultar o estado do registo da identidade digital do utilizador autenticado através do backend. | P3 | O estado apresentado no perfil corresponde ao registo efetivamente confirmado pelo serviço de identidades e associado à conta mediante verificação do controlo da chave. A ausência de registo ou indisponibilidade é indicada sem simular sucesso. |
| RF-034 | Integrar o protótipo físico com a API. | P3 | Eventos reais do dispositivo são recebidos, persistidos e apresentados sem depender do simulador. |
| RF-035 | Avaliar a possibilidade de abertura remota. | P3 | Se aprovada, demonstrar autorização no servidor, confirmação da execução física e tratamento de falhas; não apresentar abertura remota como disponível antes da implementação. |

## 5. Requisitos não funcionais

| ID | Requisito | Prioridade | Critério de aceitação |
|---|---|---|---|
| RNF-001 | Desenvolver a aplicação Android nativa em Kotlin e XML. | P1 | O código e os layouts são inspecionáveis no Android Studio; não se utiliza Jetpack Compose. |
| RNF-002 | Privilegiar Data Binding, Activities, Fragments, RecyclerView, Retrofit e Gson, de acordo com a matéria lecionada e a necessidade de cada funcionalidade. | P1 | A estrutura e os exemplos implementados permitem identificar os conceitos utilizados; soluções complementares são justificadas. |
| RNF-003 | Utilizar português de Portugal nos textos da interface. | P1 | Os ecrãs, mensagens e validações são revistos; os textos são centralizados em recursos quando aplicável. |
| RNF-004 | Validar dados na inserção e edição, tanto no cliente como no servidor. | P1 | Entradas inválidas não provocam persistência indevida ou encerramento inesperado da aplicação. |
| RNF-005 | Confirmar operações destrutivas e controlar autorizações no backend. | P1 | Testes de cancelamento, pedidos não autorizados e alteração de identificadores não permitem contornar as regras de acesso. |
| RNF-006 | Proteger a comunicação através de HTTPS no ambiente de avaliação e não utilizar Firebase ou equivalente. | P1 | A configuração final utiliza um endpoint HTTPS válido e a inspeção das dependências não identifica serviços proibidos. |
| RNF-007 | Proteger credenciais e dados sensíveis. | P1 | As palavras-passe são armazenadas no servidor através de hash adequado; não existem palavras-passe, tokens ou chaves privadas em texto simples no repositório, logs ou persistência local. A estratégia de sessão será definida na arquitetura. |
| RNF-008 | Tratar indisponibilidade da rede, erros HTTP, respostas inesperadas e ausência de dados. | P1 | Os cenários de teste produzem mensagens adequadas e permitem recuperar ou voltar a tentar quando aplicável. |
| RNF-009 | Preservar o estado necessário perante alterações de configuração, incluindo rotação do ecrã. | P1 | A rotação não provoca perda indevida de dados de formulário ou seleção, nem repetição de operações de escrita. |
| RNF-010 | Garantir consistência visual, legibilidade e utilização acessível. | P1 | A interface é testada com diferentes tamanhos de texto e ecrã; estados não são comunicados exclusivamente pela cor. |
| RNF-011 | Evitar bloquear a interface durante operações de rede. | P1 | A aplicação apresenta feedback durante pedidos e mantém a capacidade de interação necessária. |
| RNF-012 | Separar responsabilidades entre aplicação, API, persistência, simulador e serviço experimental de identidade. | P1 | A aplicação comunica com a API e não diretamente com a base de dados; as funcionalidades essenciais funcionam sem a blockchain. |
| RNF-013 | Assegurar disponibilidade dos recursos necessários durante toda a avaliação. | P1 | A API é testada a partir de um dispositivo externo autorizado, sem depender de acesso à rede privada da equipa. |
| RNF-014 | Manter código formatado e comentado, identificadores em inglês e comentários e KDoc em português de Portugal. | P1 | A revisão do código verifica as convenções estabelecidas em CONTRIBUTING.md e a fundamentação das soluções. |
| RNF-015 | Manter documentação técnica, referências externas e histórico GitHub autêntico. | P1 | O repositório Android é público, apresenta evolução real, contributos identificáveis de ambos os autores e documentação atualizada; a utilização de IA é identificada de forma transparente. |
| RNF-016 | Preparar a entrega e publicação da aplicação. | P1 | São disponibilizados código, APK, relatório PDF assinado digitalmente por ambos e publicação na Google Play através da conta dos docentes, conforme as regras e calendário oficial. |
| RNF-017 | Minimizar recolha e exposição de informação pessoal. | P1 | A localização é opcional, as permissões são solicitadas quando necessárias e os dados privados não são expostos a outras contas. |

Não são fixados valores arbitrários de latência, disponibilidade percentual ou consumo energético nesta fase. Os objetivos quantitativos serão definidos quando existir um ambiente de ensaio representativo, sobretudo para a avaliação experimental do projeto final.

## 6. Regras de negócio

| ID | Regra |
|---|---|
| RN-001 | Uma conta nova não possui dispositivos por omissão. Cada dispositivo associado possui um único proprietário, podendo existir dispositivos ainda sem proprietário. |
| RN-002 | Um utilizador pode possuir vários dispositivos e ser convidado noutros. |
| RN-003 | A associação de um dispositivo exige autenticação, validação do estado do dispositivo e prova de autorização; o comprovativo de ativação deverá ser protegido, de utilização única e validado atomicamente no servidor. |
| RN-004 | Apenas o proprietário pode editar a configuração e gerir os convidados do dispositivo no âmbito da aplicação. |
| RN-005 | Uma autorização permanente mantém-se até revogação. Uma autorização temporária expira segundo a data/hora validada pelo servidor. A revogação ou expiração impede novas operações protegidas. |
| RN-006 | Não é permitido conceder acesso duplicado ativo ao mesmo utilizador para o mesmo dispositivo. A edição deve atuar sobre a autorização existente. |
| RN-007 | Regra preliminar, sujeita a validação antes da implementação da remoção. Remover a associação não apaga automaticamente eventos; revoga os acessos associados, impede novas consultas pelo antigo proprietário e exige novo processo autorizado de ativação. A visibilidade histórica após transferência será definida para evitar exposição de dados do proprietário anterior. |
| RN-008 | A confirmação da palavra-passe serve apenas para validação do formulário e não é persistida. |
| RN-009 | Um evento deve possuir identificador, dispositivo, tipo e data/hora; o backend deve evitar duplicações quando o mesmo evento é reenviado. |
| RN-010 | A ausência de comunicação ou de leitura válida não equivale a uma caixa vazia ou porta fechada. A interface indica o estado desconhecido ou desatualizado. |
| RN-011 | Alertas são associados a destinatários autorizados; a marcação de leitura é individual. Alertas de segurança são apresentados como possíveis anomalias quando não existe evidência suficiente para confirmar a sua causa. |
| RN-012 | A identidade digital é associada ao utilizador e não substitui a autenticação da conta, a autorização de acesso ao dispositivo ou a comprovação da identidade civil. A blockchain não condiciona as operações essenciais de DAM. Os dispositivos mantêm mecanismos próprios de autenticação perante o backend. |
| RN-013 | Os dados do simulador são demonstrativos e não representam medições de um protótipo físico. |

## 7. Correspondência com as regras de avaliação de DAM

| Exigência do documento oficial | Requisitos relacionados | Evidência prevista |
|---|---|---|
| Desenvolvimento nativo e interface em português | RNF-001 a RNF-003 | Código Kotlin, layouts e ecrãs. |
| Hardware com finalidade pertinente | RF-007, RF-010 | Demonstração da câmara e, se implementado, GPS. |
| Persistência local | RF-027, RF-017 | Preferência mantida após reinício; cache se implementada. |
| Interação com API REST e dados realistas | RF-002, RF-008, RF-012 a RF-015, RF-031, RF-032, RNF-006 | Pedidos reais, respostas e demonstração do simulador. |
| Autenticação e controlo de acessos | RF-001 a RF-003, RF-018 a RF-022, RNF-005, RNF-007 | Testes de sessões e permissões. |
| Validação de inserção e edição | RF-001, RF-009, RF-019, RF-020, RNF-004 | Casos válidos e inválidos. |
| Validação de remoção | RF-011, RF-021, RNF-005 | Confirmação, cancelamento e controlo de autorização. |
| Validação da execução e usabilidade | RNF-008 a RNF-011 | Testes de falhas, navegação e rotação. |
| Informação académica e referências | RF-030, RNF-015 | Ecrã acessível a partir do início e referências no código. |
| Formatação, comentários e GitHub | RNF-014, RNF-015 | Revisão do código, histórico e documentação. |
| Google Play, disponibilidade e entrega | RNF-013, RNF-016 | Publicação, artefactos de entrega e testes externos. |

Esta matriz é preliminar. Não certifica conformidade nem substitui as regras oficiais. Durante a implementação serão acrescentadas referências aos casos de uso, ficheiros de código, testes e resultados reais.

## 8. Decisões em aberto

- Alojamento da API, versões de SDK e bibliotecas e dispositivos de teste.
- Regras detalhadas de ativação, transferência de propriedade, retenção e visibilidade histórica.
- Política de sessão, expiração de tokens, recuperação de conta e persistência segura de credenciais.
- Limiares para bateria fraca, ausência de comunicação e porta aberta durante demasiado tempo; serão configurados e testados sem pressupor características do hardware ainda não escolhido.
- Viabilidade da biometria, cache de histórico, GPS e integração do Smart Mail Identity.
- Infraestrutura de notificações push, hardware definitivo e abertura remota.
- Confirmação das datas oficiais e das condições de publicação e reutilização académica.

## 9. Validação e evolução

A versão 0.2 revê o âmbito do RF-033 e da RN-012, privilegiando a reutilização do registo de identidades de titulares desenvolvido em Computação Distribuída. Esta orientação de planeamento permanece sujeita a validação técnica. A associação entre conta e identidade, a gestão de chaves e a interface com o serviço Java serão especificadas antes de qualquer integração. Mantêm-se os identificadores e as prioridades dos requisitos.

A revisão da especificação permitirá confirmar a coerência dos requisitos com o âmbito do projeto. A consolidação dos requisitos não implica a implementação das funcionalidades. Alterações posteriores deverão ser registadas no diário de desenvolvimento e nos documentos afetados.

A etapa seguinte consiste na modelação dos casos de uso, com especial atenção à criação de conta, associação de dispositivos, consulta de estado e histórico e gestão de autorizações.

## 10. Referências

- Universidade Politécnica de Tomar (2026). Proposta de Projeto SMART-MAIL-IoT, 2026/2027, pp. 1–2.
- Universidade Politécnica de Tomar (2026). Regras de Avaliação dos Trabalhos Práticos de Desenvolvimento de Aplicações Móveis, 2026/2027, pp. 1–3.
- Materiais teóricos de DAM, documentos 1 a 8.
- Sousa, J., e Santos, M. (2026). Smart Mail Identity. Relatório de Tarefa, Fase 2, Computação Distribuída.
- [Visão e âmbito do projeto](01-project-vision.md) e decisões de planeamento discutidas pela equipa.
