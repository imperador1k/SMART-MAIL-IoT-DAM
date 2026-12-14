# Diário de desenvolvimento

Este documento regista as etapas relevantes do projeto, as decisões técnicas, os resultados de validação e as limitações identificadas. As entradas são atualizadas à medida que o trabalho é efetivamente realizado.

## 11 de dezembro de 2026 | Planeamento inicial

### Objetivo

Definir o enquadramento, o âmbito inicial e as normas de desenvolvimento da aplicação SMART-MAIL-IoT.

### Trabalho realizado

Foi criado o repositório GitHub e inicializado o projeto Android Studio, preservando a estrutura gerada pelo ambiente de desenvolvimento, sem alterações manuais à atividade principal. Foi discutida a articulação com o projeto final de licenciatura e com o trabalho de Computação Distribuída.

Foram analisadas as regras de avaliação, os materiais teóricos disponibilizados em DAM e a documentação da Fase 2 de Smart Mail Identity. Foram discutidos o público-alvo, as funcionalidades, os intervenientes, a arquitetura e as tecnologias de trabalho. Foi preparada a documentação inicial de visão, organização e normas de desenvolvimento.

### Decisões

Adotar Kotlin, layouts XML e Data Binding, com interface em português de Portugal. Manter o identificador `pt.uptomar.dam2026.smartmailiot`. Prever backend independente em Python/FastAPI com PostgreSQL e simulador IoT em consola. Manter a aplicação autónoma em relação à blockchain durante o desenvolvimento das funcionalidades essenciais. Organizar a documentação em Markdown e utilizar um quadro Kanban para a gestão de tarefas.

### Validação do projeto inicial

As verificações seguintes permanecem por confirmar neste registo. Os resultados e o ambiente de execução serão documentados após a respetiva validação.

- [ ] Confirmar que o projeto utiliza layouts XML e o identificador definido.
- [ ] Confirmar sincronização do Gradle e compilação sem erros.
- [ ] Executar a aplicação inicial num emulador ou dispositivo Android.
- [ ] Rever os ficheiros a versionar e as exclusões em `.gitignore`.
- [ ] Rever a coerência da documentação inicial com as decisões de planeamento.

### Limitações e próximos passos

Ainda não existem funcionalidades específicas da aplicação, backend, contrato da API, modelo de dados definitivo nem integração com dispositivos. A configuração efetiva do projeto Android, os resultados de compilação e os prazos oficiais carecem de confirmação.

A próxima etapa consiste em especificar os requisitos funcionais e não funcionais, com critérios de aceitação e correspondência com as regras de avaliação de DAM.

## 11 de dezembro de 2026 | Especificação inicial de requisitos

### Objetivo

Formalizar os comportamentos esperados da aplicação e das componentes de suporte, identificando requisitos verificáveis e as respetivas prioridades.

### Trabalho realizado

Após a etapa de planeamento inicial, foi elaborada a especificação preliminar de requisitos funcionais, requisitos não funcionais e regras de negócio. O documento inclui critérios de aceitação e uma correspondência preliminar com as exigências de avaliação da unidade curricular de DAM.

### Decisões

Foram distinguidas as funcionalidades essenciais, as funcionalidades complementares e as possibilidades de evolução para o projeto final. A aplicação deverá permanecer independente da integração com a blockchain e do protótipo físico durante a avaliação inicial. A utilização do simulador permitirá testar a comunicação efetiva com a API.

### Revisão da identidade digital

Durante o planeamento, foi reconsiderada a associação das identidades digitais aos dispositivos. Privilegia-se agora a associação aos utilizadores, em coerência com a prova de conceito Smart Mail Identity. A especificação na versão 0.2 revê o RF-033 e a RN-012, mantendo a prioridade P3 e a independência das funcionalidades essenciais de DAM. A associação entre conta e identidade criptográfica, a proteção das chaves e a integração Java/Python serão definidas posteriormente. Os dispositivos mantêm a necessidade de autenticação própria perante o backend.

### Validação documental

- [ ] Rever os requisitos e as prioridades no âmbito da equipa.
- [ ] Confirmar a correspondência com a visão do projeto e as regras de avaliação.
- [ ] Verificar os identificadores e a existência de critérios de aceitação verificáveis.
- [ ] Registar as alterações resultantes da revisão, caso existam.

Não foram implementadas funcionalidades nem realizados testes de execução nesta etapa. Os resultados da revisão permanecem por registar.

### Limitações e próximos passos

Permanecem em aberto a política de transferência de propriedade, a infraestrutura de alojamento, a estratégia detalhada de sessão, os limiares dos alertas e as funcionalidades condicionadas à viabilidade técnica. A próxima etapa consiste na identificação e modelação dos casos de uso.

## 11 de dezembro de 2026 | Modelação dos casos de uso

### Objetivo

Representar os intervenientes e as operações previstas para o âmbito inicial de DAM, estabelecendo uma ligação com os requisitos identificados anteriormente.

### Trabalho realizado

Foi elaborado o catálogo preliminar de casos de uso, com descrição dos fluxos principais e alternativos das operações mais relevantes. Foram produzidas duas vistas UML complementares e os respetivos ficheiros editáveis e exportações vetoriais. Foram também analisados dois documentos exploratórios anteriores do projeto final, sem os assumir como especificações aprovadas.

### Decisões

A fronteira do sistema inclui a aplicação Android e o backend. O simulador é um interveniente externo. Os papéis de proprietário e convidado são relativos ao dispositivo. Os operadores postais, a abertura física e a integração com o serviço de identidades permanecem fora do âmbito inicial. A orientação futura privilegia as identidades dos utilizadores. A revisão do RF-033 e da RN-012 não altera os casos de uso essenciais nem os diagramas produzidos.

### Validação documental

- [ ] Rever a coerência dos casos de uso e dos diagramas.
- [ ] Confirmar a correspondência com a versão aprovada dos requisitos.
- [ ] Confirmar a abertura e a legibilidade dos diagramas no Draw.io.
- [ ] Registar a data efetiva da revisão e as alterações realizadas.

A modelação foi elaborada em 11 de dezembro. A validação documental permanece por registar. Não foram realizadas alterações ao código nem testes de execução nesta etapa.

### Limitações e próximos passos

A política de remoção, a transferência de propriedade e a estratégia de sessão permanecem por definir. A etapa seguinte consiste na modelação da arquitetura e das interfaces entre componentes.

## 11 de dezembro de 2026 | Arquitetura e decisões técnicas

### Objetivo

Definir a separação de responsabilidades, as interfaces e as fronteiras de confiança do SMART-MAIL-IoT, preservando a autonomia da aplicação de DAM.

### Trabalho realizado

Foi definida a arquitetura preliminar de DAM e a evolução prevista para o projeto final. Foram elaboradas duas vistas de componentes, com fonte editável em Draw.io e exportações vetoriais. Foram elaborados quatro registos de decisões arquitetónicas relativos à organização dos componentes, abordagem Android, backend e persistência e autenticação.

### Decisões

A arquitetura mantém Kotlin, XML e Data Binding na aplicação, Python e FastAPI no backend, PostgreSQL na persistência e um simulador em consola. A aplicação comunica exclusivamente com o backend para operações remotas. Prevê-se JWT para as contas e autenticação própria dos dispositivos. A integração Java de identidades dos utilizadores permanece condicionada e independente do funcionamento essencial de DAM. A estratégia inicial de sessão em memória constitui uma opção preliminar, ainda por implementar.

### Validação documental

- [ ] Rever a coerência da arquitetura e dos quatro ADR.
- [ ] Confirmar a correspondência com os requisitos e casos de uso revistos.
- [ ] Abrir as duas páginas do diagrama no Draw.io e verificar as ligações e a legibilidade.
- [ ] Registar a data efetiva de revisão e as alterações acordadas.

Não foram realizadas alterações ao código, testes de execução ou implantação de serviços nesta etapa. A validação documental permanece por registar.

### Limitações e próximos passos

O alojamento, o contrato da API, a política de remoção e transferência, a gestão detalhada de sessão, o provisionamento de dispositivos e a integração Java/Python permanecem por definir. A etapa seguinte consiste na modelação conceptual dos dados e validação das cardinalidades e regras de negócio.

## 11 de dezembro de 2026 | Modelo conceptual de dados

### Objetivo

Representar as entidades, os atributos e as relações necessárias ao funcionamento da aplicação, preparando a transformação para o modelo relacional.

### Trabalho realizado

Foi elaborado o modelo conceptual preliminar segundo a notação de Chen, organizado em duas vistas complementares. Foram identificadas oito entidades e dez relações, descritos os atributos e estabelecidas cardinalidades de participação. O modelo foi relacionado com os requisitos, os casos de uso e a arquitetura definidos anteriormente. Foram produzidos o ficheiro editável em Draw.io e as exportações SVG e PNG.

### Decisões

A propriedade atual é distinta das autorizações de acesso. As credenciais de ativação são independentes das credenciais de autenticação dos dispositivos. O histórico de eventos distingue-se do último estado conhecido. Cada alerta possui um destinatário individual e pode existir sem evento IoT associado. A identidade digital do utilizador permanece uma extensão P3. A política de transferência de propriedade e a visibilidade histórica continuam por consolidar.

### Validação documental

- [ ] Rever as entidades, atributos e cardinalidades com a especificação de requisitos e os casos de uso.
- [ ] Analisar os cenários de conta sem dispositivos, associação, revogação, evento reenviado e alertas individuais.
- [ ] Confirmar a abertura e legibilidade das duas páginas no Draw.io.
- [ ] Registar as alterações e os resultados efetivos da revisão.

Não foram criadas tabelas nem realizadas operações de persistência nesta etapa. A validação documental permanece por registar.

### Limitações e próximos passos

A transferência de propriedade, a visibilidade histórica, a ordenação dos eventos e as políticas de credenciais e sessão carecem de definição. A etapa seguinte consiste na transformação do modelo conceptual para o modelo relacional, incluindo chaves primárias, chaves estrangeiras, restrições de integridade e análise da normalização.

## 12 de dezembro de 2026 | Modelo relacional e referências académicas

### Objetivo

Transformar o modelo conceptual numa especificação relacional adequada ao PostgreSQL e melhorar a rastreabilidade das orientações académicas.

### Trabalho realizado

Foi elaborada a versão preliminar do modelo relacional, com oito tabelas, dicionário de dados, chaves, restrições referenciais, regras transacionais e análise das opções de normalização. Foram produzidas duas vistas gráficas complementares, com fonte editável em Draw.io e exportações SVG e PNG. Foi acrescentada uma síntese das regras de avaliação de DAM e atualizada a referência correspondente nas normas de desenvolvimento.

### Decisões

Mantêm-se as entidades do modelo conceptual, a separação de credenciais, o histórico de eventos, a projeção de estado e os alertas individuais. Propõe-se impedir a reatribuição de dispositivos removidos no âmbito inicial, mediante um atributo de ciclo de vida, até existir uma política de transferência e isolamento do histórico. A opção constitui um refinamento sujeito a revisão. Prevê-se a validação de operações críticas em transações no backend. A síntese académica distingue os requisitos de avaliação das escolhas técnicas e não substitui o documento original.

### Validação documental

- [ ] Rever a correspondência entre as oito tabelas, as cardinalidades e as regras de negócio.
- [ ] Confirmar a abertura e legibilidade das duas vistas no Draw.io.
- [ ] Rever as restrições de integridade, a política de remoção e as opções de normalização.
- [ ] Confirmar as referências académicas e registar o resultado da revisão.

Não foram criadas tabelas nem executados testes de persistência. A validação documental permanece por registar.

### Limitações e próximos passos

Continuam em aberto a política de transferência de propriedade, a ordenação da telemetria, os domínios dos eventos, a validade das credenciais e a gestão de sessões. A próxima etapa consiste na especificação do contrato REST. A discussão da identidade visual global precederá a escolha definitiva do logótipo, cores e tipografia.

## 12 de dezembro de 2026 | Especificação do contrato REST

### Objetivo

Definir a comunicação entre a aplicação Android, o backend e o simulador IoT, assegurando a correspondência com os requisitos, os casos de uso e o modelo relacional.

### Trabalho realizado

Foi elaborada a versão preliminar do contrato REST, com catálogo de 18 operações, representações JSON ilustrativas, convenções de comunicação, permissões, tratamento de erros e critérios de validação. Foram diferenciados os mecanismos de autenticação de utilizadores e equipamentos, especificados os pedidos de associação e gestão de acessos e descrita a ingestão de eventos com deduplicação e atualização consistente do estado.

### Decisões

Propõe-se o prefixo de versão `/api/v1`, autenticação JWT de curta duração inicialmente em memória, credenciais independentes para equipamentos e observações completas dos sensores para evitar ambiguidades na projeção de estado. Mantém-se a autonomia face à blockchain. A política de remoção e a renovação de autorizações expiradas carecem de conciliação com os documentos anteriores. Os limites de validação e os limiares de alertas são propostas a confirmar. A exploração criativa da identidade visual conduziu à seleção de um monograma geométrico S/M, a formalizar na etapa seguinte.

### Validação documental

- [ ] Rever a correspondência das operações com os requisitos e o modelo de dados.
- [ ] Rever os formatos de pedidos e respostas, as permissões e os casos de erro.
- [ ] Conciliar as regras de remoção, renovação de autorizações e visibilidade histórica.
- [ ] Registar as decisões e os resultados efetivos da revisão.

Não foram implementados endpoints, executadas operações SQL nem realizados testes de comunicação nesta etapa. A preparação documental contou com assistência de IA.

### Limitações e próximos passos

O endereço de alojamento, os limiares dos alertas, as políticas de sessão e de provisionamento permanecem em aberto. A próxima etapa consiste em formalizar a identidade visual e preparar os recursos gráficos, seguida da prototipagem da interface.

## 14 de dezembro de 2026 | Identidade visual e recursos gráficos

### Objetivo

Consolidar a identidade visual comum às componentes do SMART-MAIL-IoT e preparar recursos gráficos editáveis para a futura prototipagem e implementação.

### Trabalho realizado

Foi documentada a direção visual selecionada em 12 de dezembro de 2026, preservando a prancha de referência. Foram reconstruídos, com assistência de IA, o monograma isométrico S/M e o lettering, incluindo as diferenças entre os dois A. Foram produzidas variantes planas claras, escuras e monocromáticas em SVG e PNG, o símbolo isolado, ícones quadrados e camadas de referência para o ícone adaptativo. Foi elaborada a versão preliminar do manual de identidade visual.

### Decisões

Mantém-se a grafia SMART-MAIL-IoT, sem slogan, e a paleta institucional grafite, esmeralda, verde luminoso e branco neutro. A adaptação plana recorre a tons auxiliares para distinguir os planos do símbolo. Prevê-se uma interface escura com superfícies neutras e acentos verdes. A tipografia funcional, os componentes de interface e as normas de contraste serão definidos durante a prototipagem.

### Validação documental e gráfica

- [x] Validar a estrutura XML dos recursos SVG e gerar as exportações PNG.
- [x] Inspecionar visualmente a prancha de variantes renderizadas.
- [ ] Rever a fidelidade gráfica e abrir os recursos numa ferramenta de edição vetorial.
- [ ] Confirmar a legibilidade em tamanhos reduzidos e o recorte dos ícones no ambiente Android.
- [ ] Validar os contrastes da futura interface e registar os resultados.

### Limitações e próximos passos

Os contornos são uma reconstrução da referência raster, não os ficheiros vetoriais originais. A aplicação dos recursos ao equipamento físico e a configuração do ícone adaptativo ainda não foram testadas. Não foram alterados ficheiros da aplicação nem implementadas funcionalidades. A próxima etapa consiste na definição dos fluxos de navegação, wireframes e protótipos da interface.

## 14 de dezembro de 2026 | Conceção da interface e prototipagem

### Objetivo

Definir a organização visual e os fluxos de utilização da aplicação, relacionando os ecrãs com os requisitos, os casos de uso e o contrato REST.

### Trabalho realizado

Foram produzidas 35 vistas e estados por tema, em 70 recursos SVG, duas pranchas de apresentação e um protótipo HTML autónomo de navegação. A documentação regista as opções de interface, os percursos essenciais, os estados alternativos e a rastreabilidade. Foram reutilizados os elementos gráficos da identidade visual, com assistência de IA na preparação dos protótipos.

### Decisões

Adota-se como referência uma navegação inferior com Início, Histórico, Alertas e Perfil. O tema escuro utiliza superfícies grafite neutras e acentos verdes. A informação académica permanece disponível antes da autenticação. As vistas de proprietário e convidado distinguem as ações autorizadas. Não são apresentadas como disponíveis as funcionalidades condicionadas de integração com blockchain, abertura remota, biometria ou notificações push.

### Validação do protótipo

- [x] Verificar a estrutura XML das vistas SVG e renderizar as pranchas principais.
- [x] Ensaiar a navegação de referência no Chromium através do carregamento direto do conteúdo HTML, incluindo registo, conta vazia, associação, consulta como convidado, gestão de acessos, cancelamento de revogação, tema e erro de rede.
- [ ] Rever a proposta visual e os fluxos de utilização.
- [ ] Confirmar a abertura local do HTML e a importação dos SVG na ferramenta de prototipagem.
- [ ] Consolidar as decisões em aberto antes da implementação.

### Limitações e próximos passos

Os campos são ilustrativos e os cliques não executam operações reais. Não foram implementados layouts Android, endpoints, persistência nem integração de hardware. A política do navegador de ensaio impediu a abertura direta do ficheiro local; o conteúdo foi testado no Chromium. Os testes de acessibilidade, dispositivos, sessão e permissões reais permanecem pendentes. A etapa seguinte consiste na revisão de coerência e na preparação da configuração técnica inicial, após validação da conceção.
