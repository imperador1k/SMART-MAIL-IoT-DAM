# SMART-MAIL-IoT

Aplicação Android para monitorização e gestão segura de caixas de correio inteligentes e pequenos cacifos de encomendas, desenvolvida no âmbito da unidade curricular de Desenvolvimento de Aplicações Móveis da Licenciatura em Engenharia Informática da Universidade Politécnica de Tomar, no ano letivo 2026/2027.

## Objetivos

A aplicação pretende permitir a associação de dispositivos, a consulta do seu estado e histórico de eventos, a apresentação de alertas e a gestão de acessos autorizados. Constitui uma componente do projeto final de licenciatura SMART-MAIL-IoT, mantendo autonomia funcional para efeitos de avaliação em DAM.

## Tecnologias previstas

| Componente | Tecnologia |
|---|---|
| Aplicação móvel | Android nativo, Kotlin e XML |
| Ligação entre dados e interface | Data Binding |
| Comunicação | API REST, Retrofit e Gson |
| Backend independente | Python e FastAPI |
| Persistência no servidor | PostgreSQL |
| Controlo de versões | Git e GitHub |

O backend e o simulador IoT serão desenvolvidos separadamente. A integração com o serviço experimental Smart Mail Identity de Computação Distribuída e com o protótipo físico será avaliada em fases posteriores.

## Estado do projeto

O projeto encontra-se na fase inicial de planeamento. A estrutura Android foi criada no Android Studio e ainda não contém funcionalidades específicas do SMART-MAIL-IoT. As tecnologias e funcionalidades descritas representam decisões de trabalho ou objetivos de desenvolvimento, não capacidades já implementadas.

Identificador da aplicação `pt.uptomar.dam2026.smartmailiot`.

## Documentação

- [Visão e âmbito](docs/01-project-vision.md)
- [Diário de desenvolvimento](docs/development-log.md)
- [Normas de desenvolvimento](CONTRIBUTING.md)

As instruções de instalação, configuração da API e utilização serão acrescentadas quando existir uma versão funcional. Os requisitos, diagramas, testes e decisões técnicas serão versionados progressivamente.

## Autores

João Manuel Santos e Sousa e Miguel Pereira Santos.

Licenciatura em Engenharia Informática, Universidade Politécnica de Tomar.

## Utilização de inteligência artificial e recursos externos

Recorremos a ferramentas de inteligência artificial como apoio à discussão técnica, à redação e revisão da documentação e ao desenvolvimento. Assumimos a responsabilidade pelas decisões, pela validação dos resultados e pela compreensão do código. As referências a bibliotecas, código externo e ferramentas utilizadas serão registadas ao longo do desenvolvimento e na secção de informação da aplicação.
