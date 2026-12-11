# Visão e âmbito do projeto

Versão 0.1 | 11 de dezembro de 2026 | Preliminar

## 1. Enquadramento

O SMART-MAIL-IoT é um projeto de licenciatura que pretende desenvolver um sistema inteligente de monitorização e gestão segura de correio e encomendas. No âmbito de Desenvolvimento de Aplicações Móveis (DAM), pretende-se desenvolver a aplicação Android de forma a permitir a sua reutilização e integração no projeto final anual.

A aplicação deverá funcionar de forma autónoma relativamente ao protótipo físico e ao serviço experimental de identidades digitais durante a avaliação de DAM. A utilização de um simulador permitirá testar a comunicação e os fluxos de dados sem depender da disponibilidade dos sensores reais.

## 2. Problema e público-alvo

A receção de correspondência e pequenas encomendas nem sempre pode ser acompanhada presencialmente. Pretende-se disponibilizar aos proprietários e utilizadores autorizados uma forma de consultar remotamente o estado dos seus dispositivos, identificar eventos relevantes e gerir permissões de acesso.

O público-alvo inicial é constituído por particulares com uma ou mais caixas de correio ou pequenos cacifos inteligentes.

## 3. Objetivo geral

Desenvolver uma aplicação Android nativa, em Kotlin e XML, com uma interface em português de Portugal, que permita gerir dispositivos de correio inteligentes e consultar informação disponibilizada por uma API REST, respeitando os requisitos da unidade curricular.

## 4. Âmbito funcional previsto

| Área | Funcionalidade prevista |
|---|---|
| Conta | Registo, autenticação e término de sessão |
| Dispositivos | Associação de vários dispositivos, configuração, consulta e remoção validada da associação |
| Hardware móvel | Leitura de QR Code pela câmara e registo de localização através do GPS |
| Monitorização | Consulta do estado, presença de correio quando suportada, porta, bateria e última comunicação |
| Histórico | Consulta de eventos com filtros por dispositivo, data e tipo |
| Alertas | Consulta de alertas e situações anómalas na aplicação |
| Acessos | Concessão, edição e revogação de permissões permanentes ou temporárias a convidados |
| Persistência local | Armazenamento de preferências não sensíveis e dados locais necessários |
| Estatísticas | Indicadores simples sobre a atividade dos dispositivos |
| Informação académica | Autores, curso, unidade curricular, ano letivo e referências, acessíveis a partir do ecrã inicial |

Cada dispositivo terá um proprietário e poderá possuir vários utilizadores convidados. O registo de uma conta não implica a existência de dispositivos associados. O backend deverá validar a propriedade e as autorizações em todas as operações protegidas.

As funcionalidades de monitorização dependentes de sensores serão inicialmente demonstradas através de dados simulados e posteriormente validadas com o protótipo físico.

## 5. Evolução e limites do âmbito

A integração com o Smart Mail Identity, a abertura remota da fechadura, as notificações push e a comunicação com o protótipo físico são possibilidades de evolução. A biometria e a consulta offline de histórico serão avaliadas segundo a disponibilidade de tempo e a viabilidade técnica. Não são consideradas funcionalidades já implementadas.

A aplicação não dependerá da blockchain para as operações essenciais de DAM. O desenvolvimento de uma área administrativa global na aplicação não é prioritário. A base de dados relacional deverá suportar a gestão corrente dos dados.

## 6. Orientação tecnológica

A aplicação será desenvolvida em Android Studio, utilizando Kotlin, XML e Data Binding. A comunicação com o backend será realizada através de REST, com Retrofit e Gson. Prevê-se um backend Python com FastAPI, base de dados PostgreSQL e simulador IoT em consola. A infraestrutura de alojamento será definida posteriormente.

A organização dos componentes em repositórios independentes permitirá desenvolver e avaliar a aplicação sem depender da conclusão dos restantes trabalhos. A integração futura será fundamentada por contratos de comunicação e versões identificáveis dos componentes.

## 7. Qualidade e critérios gerais de sucesso

A solução deverá apresentar funcionalidades coerentes com o tema, validação de dados, controlo de acessos, tratamento de erros, persistência local e usabilidade. Deverá ser possível demonstrar a utilização efetiva do hardware móvel e a comunicação com uma API REST. A documentação e o histórico de versões devem evidenciar a evolução do trabalho, as decisões técnicas e os contributos individuais dos dois elementos da equipa.

A publicação na Google Play, a disponibilidade dos recursos durante a avaliação e a preparação da defesa são também critérios de conclusão, de acordo com as regras da unidade curricular.

## 8. Estado e decisões por concluir

Nesta fase existe apenas a estrutura inicial do projeto Android. Os requisitos detalhados, o modelo de dados, os diagramas, o contrato da API, os protótipos e o plano de testes serão desenvolvidos nas etapas seguintes. A seleção de componentes físicos, alojamento, estratégia de notificações futuras e eventual integração do serviço de identidades ainda necessitam de validação.

## 9. Referências de enquadramento

Universidade Politécnica de Tomar (2026). Proposta de Projeto SMART-MAIL-IoT, 2026/2027.

Universidade Politécnica de Tomar (2026). Regras de Avaliação dos Trabalhos Práticos de Desenvolvimento de Aplicações Móveis, 2026/2027.

Sousa, J., e Santos, M. (2026). Smart Mail Identity. Relatório de Tarefa, Fase 2, Computação Distribuída.
