# Arquitetura do sistema

Versão 0.1 | 11 de dezembro de 2026 | Preliminar

## 1. Objetivo e estado

Este documento apresenta a arquitetura preliminar do SMART-MAIL-IoT no âmbito de DAM e a sua evolução possível para o projeto final. Complementa a [visão](01-project-vision.md), a [especificação de requisitos](02-requirements.md) na versão 0.2 e os [casos de uso](03-use-cases.md) na versão 0.2. A arquitetura encontra-se em fase de definição e validação. Não representa serviços implementados, infraestruturas contratadas ou resultados de testes.

## 2. Princípios arquitetónicos

A solução segue uma arquitetura cliente-servidor, com separação entre apresentação, regras de negócio e persistência. A aplicação Android não acede diretamente ao PostgreSQL. O backend é a autoridade sobre as permissões e o estado persistido dos dispositivos. A interface de comunicação deve permanecer independente da tecnologia de implementação de cada componente.

O desenvolvimento inicial privilegia os conteúdos lecionados em DAM e a simplicidade necessária à defesa. A integração física e o serviço de identidades digitais não constituem dependências das funcionalidades essenciais.

## 3. Vistas de componentes

- [Arquitetura funcional de DAM](diagrams/architecture-dam.svg)
- [Evolução prevista para o projeto final](diagrams/architecture-project.svg)
- [Fonte editável em Draw.io, com duas páginas](diagrams/architecture-diagram.drawio)

As setas representam a direção de iniciação dos pedidos ou das operações, não a sequência temporal. As respostas seguem a mesma ligação. Na segunda vista, as ligações tracejadas identificam integrações futuras, ainda por validar. A base de dados e o backend estão dentro da fronteira lógica do sistema. O simulador representa uma fonte externa de eventos, tal como o dispositivo físico virá a representar.

## 4. Responsabilidades dos componentes

| Componente | Responsabilidade | Tecnologia prevista | Âmbito |
|---|---|---|---|
| Aplicação Android | Apresentação, navegação, validação de formulários, consulta e gestão de recursos autorizados | Kotlin, XML, Data Binding, Fragments, Retrofit e Gson | DAM |
| Backend | Autenticação, autorização, validação, gestão de dispositivos e acessos, processamento de eventos e alertas | Python e FastAPI | DAM, reutilizável no projeto final |
| Persistência central | Contas, dispositivos, permissões, eventos e alertas | PostgreSQL | DAM |
| Simulador | Produzir eventos e estados identificados e enviar pedidos efetivos à API | Python em consola | DAM |
| Persistência local | Preferências não sensíveis e, se viável, cópias locais de dados autorizados | SharedPreferences e armazenamento interno privado | DAM, cache avançada P3 |
| Serviço de identidades | Registar e verificar identidades criptográficas de utilizadores | Java, Smart Mail Identity, Ed25519 e PoA | Evolução P3 |
| Dispositivo físico | Deteção de eventos, estado energético e comunicação autenticada | Microcontrolador e sensores a selecionar | Evolução P3 |

## 5. Organização proposta da aplicação Android

A estrutura de packages segue a organização dos exemplos de API do professor, adaptada ao domínio do projeto. Os packages e classes serão criados apenas quando necessários. Os nomes abaixo são indicativos.

| Package ou recurso | Responsabilidade | Exemplos previstos |
|---|---|---|
| `ui.activity` | Atividades de entrada, autenticação e área principal | `LoginActivity`, `MainActivity`, `AboutActivity` |
| `ui.fragment` | Conteúdos da navegação inferior e vistas reutilizáveis | `DevicesFragment`, `HistoryFragment`, `AlertsFragment`, `ProfileFragment` |
| `ui.adapter` | Adaptadores de listas | `DeviceListAdapter`, `EventListAdapter` |
| `model` | Objetos do domínio e representações de pedidos e respostas | `Device`, `MailEvent`, `User`, `TokenJWT` |
| `retrofit` | Configuração do cliente HTTP e conversão JSON | `RetrofitInitializer` |
| `retrofit.service` | Interfaces das operações remotas | `AuthService`, `DeviceService`, `EventService` |
| `storage` | Gestão de preferências e dados locais | `PreferencesManager` |
| `res/layout` | Interfaces XML | Layouts das atividades, fragmentos e elementos de lista |
| `res/values` | Recursos de texto, estilos e valores reutilizáveis | `strings.xml`, recursos de temas |

O identificador `pt.uptomar.dam2026.smartmailiot` será preservado. A navegação inferior com fragmentos constitui uma adaptação da matéria de fragmentos. O recurso a `BottomNavigationView` deverá ser fundamentado e referenciado, sem atribuir ao professor conteúdos que não estejam nos materiais fornecidos.

A ligação entre dados e vistas deverá recorrer a Data Binding, e não apenas a View Binding. As operações de rede serão assíncronas, inicialmente com `Call`, `enqueue`, `onResponse` e `onFailure`, seguindo a abordagem lecionada. Devem ser considerados o ciclo de vida dos componentes, a rotação do ecrã, o cancelamento de pedidos quando adequado e a apresentação de estados de carregamento, vazio e erro. A estrutura pode evoluir quando a complexidade o justificar, sem introduzir frameworks apenas por conveniência estética ou tecnológica.

## 6. Backend, persistência e comunicação

O backend disponibilizará uma API REST com representações JSON. A organização interna proposta separa as operações HTTP, as regras de negócio e o acesso à base de dados, sem impor uma framework adicional de persistência nesta fase. As interfaces e os modelos relacionais serão especificados nas etapas seguintes.

A aplicação e o simulador comunicarão com o backend por HTTPS no ambiente de avaliação. A base de dados não será exposta diretamente aos clientes. O simulador utilizará credenciais próprias, distintas dos tokens de utilizador, associadas ao dispositivo que representa. O formato de eventos, as operações disponíveis e a forma de provisionar as credenciais serão definidos no contrato da API.

Os eventos recebidos devem ser validados e persistidos de forma consistente. A atualização do estado e a criação dos alertas associados devem evitar resultados parciais e duplicações. O identificador do evento permitirá tratar reenvios sem repetir efeitos; a política de ordenação, data/hora e limiares será definida antes da implementação. Uma deteção de passagem de objeto não implica, por si só, a capacidade de contar objetos ou comprovar a entrega postal.

## 7. Fluxos arquitetónicos principais

| Fluxo | Interação prevista | Rastreabilidade |
|---|---|---|
| Autenticação | Android envia credenciais ao backend, que as valida e emite uma sessão. | UC-02, RF-002 |
| Associação | Android lê o código e envia o comprovativo de ativação; o backend valida e consome o comprovativo atomicamente. | UC-08, RF-007 a RF-010, RN-003 |
| Monitorização | Android consulta o backend, que valida a permissão e devolve o último estado conhecido. | UC-09, RF-012, RF-013, RF-022 |
| Eventos | Simulador envia evento autenticado; backend valida, persiste e atualiza o estado; Android consulta os dados. | UC-15, RF-031, RF-032 |
| Autorizações | Proprietário solicita concessão, alteração ou revogação; backend verifica a propriedade e aplica a regra de validade. | UC-14, RF-018 a RF-022 |

Não existe abertura remota no âmbito inicial. A atualização dos estados e alertas será efetuada por consulta da API, sem assumir entrega instantânea nem utilização de Firebase.

## 8. Segurança e fronteiras de confiança

A aplicação é um cliente e não uma autoridade de segurança. A validação local melhora a usabilidade, mas o servidor repete as verificações e aplica as regras de acesso em cada operação protegida. A propriedade e as autorizações são relativas a cada dispositivo e não devem ser inferidas apenas de um papel enviado pelo cliente ou de um token antigo.

A autenticação de contas seguirá o modelo JWT estudado em DAM. As palavras-passe serão protegidas no servidor com uma função de derivação/hash adequada para palavras-passe. A confirmação da palavra-passe não será persistida. A emissão, duração, renovação e revogação dos tokens serão especificadas antes da implementação. Como base simples, prevê-se manter o token de acesso em memória e exigir nova autenticação quando a sessão terminar. Persistência segura da sessão e desbloqueio biométrico são extensões P3, não substitutos da autorização do servidor.

SharedPreferences destina-se a preferências não sensíveis. Não guardar palavras-passe, tokens ou chaves privadas em texto simples. A consulta offline avançada dependerá de uma política de cache por conta, validade e limpeza ao terminar a sessão. A informação antiga deverá ser identificada como tal.

O QR Code de associação não constitui prova de propriedade quando contém apenas um identificador público. A associação exigirá um comprovativo de ativação protegido e de utilização única. A autenticação dos dispositivos e do simulador será independente da autenticação dos utilizadores.

## 9. Integração futura com Computação Distribuída e IoT

O Smart Mail Identity manter-se-á como componente Java independente. A Fase 2 documenta registos de titulares com Ed25519, autoridade PoA e validação local. A Fase 3 prevê comunicação P2P, sincronização, Merkle e interface gráfica; a sua conclusão não está confirmada. A interface de integração com Python não existe ainda.

A orientação atual associa identidades digitais a utilizadores, em coerência com o RF-033 e a RN-012 revistos. A associação entre conta e identidade exigirá prova de controlo da chave. Um registo de identidade não comprova identidade civil nem concede acesso a um dispositivo. O estado apenas será apresentado no perfil quando obtido de uma integração real. Os dispositivos manterão credenciais próprias, independentemente da blockchain.

A futura integração física substituirá ou complementará o simulador através de uma interface definida com o backend. A escolha de microcontrolador, sensores, protocolo de comunicação, compartimentos e alimentação permanece em aberto. A segurança de eventual atuação física e os ensaios de latência, fiabilidade e consumo serão tratados no projeto final. Não serão executados comandos antigos de abertura automaticamente após reconexão.

## 10. Alojamento e evolução operacional

Inicialmente, os serviços poderão ser executados num ambiente local de desenvolvimento. O ambiente de avaliação deverá disponibilizar uma API acessível por HTTPS aos avaliadores, sem dependência de acesso à rede privada da equipa. O alojamento, a gestão de segredos, os mecanismos de cópia de segurança e as instruções de instalação serão especificados quando existir uma configuração concreta. Não existe ainda um diagrama de implantação, porque não há infraestrutura definida.

Os componentes serão mantidos em repositórios independentes durante o desenvolvimento, permitindo avaliação autónoma e futura integração mediante referências a versões identificáveis. Os repositórios de suporte e de integração global ainda não estão confirmados como criados.

## 11. Decisões arquitetónicas e questões em aberto

- [ADR-001 | Separação dos componentes e repositórios](decisions/ADR-001.md)
- [ADR-002 | Abordagem Android nativa](decisions/ADR-002.md)
- [ADR-003 | Backend e persistência relacional](decisions/ADR-003.md)
- [ADR-004 | Autenticação e fronteiras de confiança](decisions/ADR-004.md)

Permanecem em aberto a política de transferência de propriedade e visibilidade histórica, a duração e renovação da sessão, o provisionamento dos dispositivos, os limiares e a ordenação dos eventos, a infraestrutura de alojamento e os detalhes da integração Java/Python. O modelo conceptual de dados será desenvolvido na etapa seguinte. As decisões serão consolidadas à medida que forem validadas as interfaces e as condições de implementação.

## 12. Referências de trabalho

- Regras de Avaliação dos Trabalhos Práticos de DAM, 2026/2027, secções Execução do trabalho, Trabalho, Entrega e Defesa.
- Materiais teóricos de DAM, documentos 2 a 8, com destaque para Aplicações Android Simples, Data Binding, Fragmentos, API, Internal, External Storage and Cache e API com autenticação.
- Proposta de Projeto SMART-MAIL-IoT, 2026/2027, objetivos e plano de trabalho.
- Smart Mail Identity, relatório e apresentação da Fase 2, dezembro de 2026, secções 2 a 6 e evolução da Fase 3.
- MPEP 4.0 e Ideias para Projeto Distribuído, documentos exploratórios históricos, não especificações vigentes.
