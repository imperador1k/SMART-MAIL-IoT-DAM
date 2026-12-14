# Conceção da interface e prototipagem

Versão 0.1 | 14 de dezembro de 2026  
Estado | Preliminar

## 1. Objetivo e âmbito

A conceção da interface estabelece a organização visual, a navegação e os estados de interação da aplicação Android, antes da implementação. A solução tem por base a [especificação de requisitos](02-requirements.md), os [casos de uso](03-use-cases.md), a [arquitetura](04-architecture.md), o [contrato REST](07-api-contract.md) e a [identidade visual](08-brand-identity.md). A prioridade incide nas funcionalidades P1 e nas funcionalidades P2 previstas para DAM. A autenticação biométrica, a cache avançada, a identidade digital dos utilizadores, a abertura remota e as notificações push não são representadas como funcionalidades disponíveis.

Os protótipos utilizam dados fictícios e não comunicam com a API. Os controlos e campos ilustram a interação pretendida. A aplicação Android mantém-se inalterada.

## 2. Sistema visual

Preserva-se o monograma e o lettering do manual da marca. As cores abaixo constituem uma proposta funcional para a interface, distinta da paleta institucional. No tema escuro predominam superfícies neutras, com verde nos destaques. O texto normal deve atingir um contraste de pelo menos 4,5:1 e os elementos gráficos essenciais pelo menos 3:1, sujeitos a verificação no dispositivo. Estados são comunicados através de texto e iconografia, não apenas por cor.

| Elemento | Claro | Escuro |
|---|---|---|
| Fundo | `#F5F7F6` | `#101112` |
| Superfície | `#FFFFFF` | `#202224` |
| Texto principal | `#0B0F0E` | `#F5F7F6` |
| Texto secundário | `#52615B` | `#B6BFBB` |
| Destaque e ação principal | `#006B4B` | `#00D38A` |
| Texto sobre ação principal | `#FFFFFF` | `#0B0F0E` |
| Superfície de destaque | `#E2F3EA` | `#19362D` |
| Contorno decorativo | `#D1DDD7` | `#414846` |
| Erro | `#A12731` | `#FFB3B7` |
| Aviso | `#865400` | `#F5C675` |

A tipografia de referência dos SVG é Inter, com alternativa Arial ou sans-serif. Para a implementação Android prevê-se inicialmente a família sans-serif do sistema, sem incorporar ficheiros de fontes neste commit. A escolha final depende da revisão visual e de acessibilidade. O lettering da marca mantém-se em contornos vetoriais.

As pranchas utilizam uma área de referência de 390 × 844 unidades. Não se trata de uma resolução fixa para Android. Os layouts futuros devem adaptar-se a diferentes dimensões, densidades, orientação e escala de texto. Prevêem-se margens de referência de 24 dp, espaçamento em múltiplos de 4 e 8 dp, áreas de toque de pelo menos 48 dp, cartões de cantos moderadamente arredondados e textos em sp. Os valores do protótipo não comprovam a conformidade dos futuros layouts Android.

## 3. Estrutura de navegação

A área pública contém boas-vindas, início de sessão, criação de conta e informação académica. Após criação de conta, apresenta-se o início de sessão, conforme API-01. Uma conta nova não possui dispositivos. A navegação autenticada tem quatro destinos principais.

| Área | Destinos secundários |
|---|---|
| Início | Adicionar dispositivo, detalhes, editar, remover associação, autorizações |
| Histórico | Filtrar por dispositivo, tipo e datas, estatísticas |
| Alertas | Lista, detalhes e marcação de leitura |
| Perfil | Editar nome, preferências, guia, informação académica e terminar sessão |

As ações de edição e gestão de acessos são apresentadas apenas ao proprietário do dispositivo. O convidado dispõe de consulta autorizada. A ocultação dos controlos não substitui a validação de permissões no backend. As coordenadas precisas não são apresentadas ao convidado.

## 4. Catálogo de ecrãs e rastreabilidade

Os ficheiros SVG possuem o mesmo nome base nas pastas `prototypes/screens/light` e `prototypes/screens/dark`. Cada linha agrupa ecrãs que partilham a mesma finalidade. Os estados alternativos completam as vistas principais sem criar funcionalidades adicionais.

| Ecrãs (nomes base) | Requisitos | Caso de uso | API |
|---|---|---|---|
| welcome, login, invalid, register | RF-001, RF-002, RF-030 | UC-01, UC-02, UC-04 | API-01, API-02 |
| empty, home | RF-006, RF-026 | UC-07 | API-05 |
| scan, activate, location | RF-007 a RF-010 | UC-08 | API-06 |
| device, guest, unknown, error | RF-012, RF-013, RF-022; RNF-008 | UC-09 | API-07, API-05 |
| history, filters, noevents, stats | RF-014 a RF-016, RF-022 | UC-10 | API-10, API-11 |
| alerts, noalerts, alertdetail, alertmail, alertclosed | RF-023, RF-024 | UC-11 | API-16, API-17 |
| access, invite, editaccess, expired, revoke | RF-018 a RF-022 | UC-14 | API-12 a API-15 |
| editdevice, remove | RF-009 a RF-011 | UC-12, UC-13 | API-08, API-09 |
| profile, editprofile, prefs | RF-003, RF-004, RF-027, RF-028 | UC-03, UC-05 | API-03, API-04; sessão e preferências locais |
| guide | RF-029 | UC-06 | Não aplicável |
| about | RF-030 | UC-04 | Não aplicável |
| session | RF-002, RF-003; RNF-008 | UC-02, UC-03 | API-02; resposta 401 |

RF-031 e RF-032 são componentes de suporte. A respetiva validação depende da comunicação real entre simulador, backend e aplicação e não é substituída pelo protótipo.

## 5. Fluxos essenciais

1. Registo e autenticação. Boas-vindas → criar conta → iniciar sessão → área pessoal vazia. A confirmação de palavra-passe é validada localmente e não enviada ao servidor. O e-mail duplicado e credenciais inválidas devem produzir mensagens adequadas.
2. Associação. Início → QR ou identificação manual → código de ativação e nome → localização opcional → confirmação pelo servidor. A leitura do QR não constitui prova de propriedade. A recusa de GPS não impede a associação; a recusa da câmara permite introdução manual. O protótipo representa a transição para um conjunto de dispositivos fictícios, não um registo efetivo.
3. Monitorização. Início → dispositivo → estado, última comunicação e atualização. Quando `state` é nulo, apresentar informação desconhecida; valores nulos de sensores não equivalem a ausência de correio. A falha de consulta não deve simular sucesso.
4. Gestão de acessos. Detalhes do proprietário → autorizações → concessão, alteração ou revogação. A revogação exige confirmação. Uma autorização expirada não é reativada retroativamente; a política de encerramento e nova concessão deve ser conciliada antes da implementação.
5. Histórico e alertas. Listar apenas recursos autorizados, aplicar filtros e distinguir lista vazia de erro. As estatísticas contam eventos, não objetos. Cada destinatário possui o seu estado de leitura. A consulta do convidado é limitada pelo período autorizado, conforme contrato preliminar.
6. Remoção. Editar dispositivo → confirmação → remoção após validação do servidor. A proposta de retirada sem reatribuição encontra-se por consolidar com RN-007 e o modelo conceptual. Não se introduz transferência de propriedade nesta etapa.
7. Perfil e preferências. Alterar apenas o nome da conta, manter o e-mail como não editável, selecionar tema claro, escuro ou sistema e consultar a informação académica. A persistência de preferências será implementada através de SharedPreferences. Terminar sessão remove ou torna inacessíveis os dados privados locais.

## 6. Estados e validações a implementar

| Situação | Comportamento previsto |
|---|---|
| Pedido em curso | Apresentar progresso e impedir submissões duplicadas sem bloquear a interface. |
| Campos inválidos | Mensagem junto do campo e preservação dos restantes dados não sensíveis. |
| Credenciais incorretas | Mensagem genérica, sem indicar se a conta existe. |
| Código QR inválido ou câmara recusada | Explicar a situação e permitir introdução manual. |
| Ativação recusada ou já utilizada | Manter os dados não sensíveis do formulário e apresentar erro adequado. |
| GPS recusado ou indisponível | Continuar sem localização. |
| Sem rede ou erro inesperado | Explicar que os dados não estão disponíveis e permitir nova tentativa. |
| Sem observações | Apresentar estado desconhecido, sem inferir valores. |
| Lista sem resultados | Mensagem de estado vazio, com possibilidade de ajustar filtros. |
| Sessão expirada | Regressar à autenticação e impedir acesso aos dados protegidos. |
| Autorização expirada/revogada | Retirar acesso a novos pedidos e atualizar a lista de dispositivos. |
| Remoção ou revogação | Solicitar confirmação; só apresentar sucesso após resposta válida. |

A cache de histórico e estado é P3. A primeira versão não deve apresentar informação privada guardada offline como se fosse uma observação atual. A autorização deve ser revalidada quando pertinente.

## 7. Protótipos e ferramentas

- [Protótipo navegável HTML](prototypes/prototype.html), autónomo e sem dependências externas. Permite percorrer ecrãs e alterar o tema. Os formulários são representações estáticas, não campos editáveis; os cliques demonstram fluxos, não operações persistentes.
- [Prancha clara](prototypes/preview-light.png) e [prancha escura](prototypes/preview-dark.png), com oito vistas principais por tema.
- 35 vistas e estados por tema, num total de 70 SVG editáveis. Podem ser importados individualmente para Figma ou Inkscape. A ligação entre frames no Figma deverá ser criada manualmente a partir dos percursos de referência. Não foi produzido um ficheiro Figma nativo.

O protótipo HTML é um artefacto de design e não integra o código da aplicação. Os dados fictícios não constituem credenciais de acesso. As opções externas de exploração permitem abrir vistas isoladas, não representam permissões reais. Não foram efetuadas operações REST, leitura de QR, GPS, autenticação ou persistência. Na informação académica reservam-se espaços para os dados e fotografias exigidos; a integração desses elementos e das referências concretas será efetuada na implementação, evitando publicação desnecessária de dados pessoais no protótipo público.

## 8. Revisão e critérios de aceitação da interface

A estrutura XML dos SVG foi verificada. As pranchas principais foram renderizadas. Foram ensaiados no Chromium, com o conteúdo HTML carregado diretamente no navegador de teste, os percursos de registo, início de sessão, conta vazia, associação simulada, consulta como convidado, gestão de acessos, cancelamento de revogação, alternância de tema e recuperação de falha de rede. Não foram observados erros JavaScript nesse ensaio. A abertura direta por URL file:// não foi possível no ambiente de ensaio devido à política do navegador; a utilização local deve ser confirmada. Estes resultados dizem respeito à navegação do protótipo, não às funcionalidades Android.

Antes da implementação, rever a identidade visual, a navegação, os campos, as permissões e os estados alternativos. A revisão técnica deverá conciliar a política de retirada de dispositivos, a renovação de autorizações, a visibilidade dos alertas após revogação e a estratégia de sessão. Os critérios RNF-009 a RNF-011 serão validados no Android com rotação, diferentes tamanhos de texto e ecrã, pedidos de rede e tecnologias de assistência. Não se considera concluída a validação de acessibilidade nesta fase.
