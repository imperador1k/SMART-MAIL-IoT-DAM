# Identidade visual do SMART-MAIL-IoT

Versão 0.1 | 14 de dezembro de 2026  
Estado | Conceito selecionado e recursos vetoriais preliminares

## 1. Enquadramento

A identidade visual constitui uma componente transversal do SMART-MAIL-IoT, abrangendo a aplicação Android, a documentação, o serviço de identidades digitais e o futuro protótipo físico. Pretende-se estabelecer uma linguagem gráfica reconhecível e coerente, sem condicionar a arquitetura técnica do sistema. O posicionamento privilegia tecnologia acessível, segurança, confiança e conectividade.

## 2. Exploração e seleção

Foram exploradas alternativas gráficas centradas na correspondência, na geometria modular, no espaço negativo e na conectividade. As primeiras propostas recorreram a referências literais, como envelopes e sinais de comunicação sem fios. A exploração evoluiu para um monograma abstrato com duas leituras complementares.

Em 12 de dezembro de 2026 foi selecionada a direção visual representada na prancha de referência abaixo. O conceito combina as iniciais S e M numa estrutura isométrica que evoca uma caixa de correspondência ou uma encomenda. A opção reduz a dependência de pictogramas convencionais e permite utilizar o símbolo independentemente do nome.

![Conceito selecionado](branding/concepts/approved-concept.webp)

A exploração criativa recorreu a ferramentas de inteligência artificial generativa. A seleção do conceito e as orientações gráficas decorreram da discussão de projeto. A reconstrução vetorial preliminar foi realizada com assistência de IA, preservando a geometria geral do conceito selecionado. Os recursos ainda carecem de revisão visual antes de serem utilizados na publicação da aplicação.

## 3. Construção gráfica

A zona superior do símbolo evoca a letra S e a continuidade do fluxo de informação. A estrutura inferior sugere a letra M e os planos de uma caixa. A leitura conjunta associa a correspondência física à comunicação digital. Trata-se de uma interpretação gráfica, não de uma descrição da arquitetura ou de uma garantia de segurança.

O lettering utiliza formas geométricas próprias. O primeiro A apresenta um elemento triangular interior, enquanto o segundo A inclui um traço interior curvo. A forma do S e o destaque cromático de IoT reforçam a identidade. Mantém-se a grafia SMART-MAIL-IoT, sem slogan. O lettering foi construído com contornos vetoriais e não constitui uma família tipográfica para utilização em texto corrido.

As versões planas eliminam os efeitos de brilho e os degradês da prancha original. A simplificação facilita a reprodução em ecrãs, impressão e aplicações monocromáticas. Os contornos foram reconstruídos a partir da referência raster, pelo que não representam os ficheiros de origem da imagem gerada.

![Variantes vetoriais preliminares](branding/brand-kit-preview.png)

## 4. Paleta cromática

| Cor | HEX | Finalidade |
| --- | --- | --- |
| Grafite | `#0B0F0E` | Base neutra escura e contraste |
| Esmeralda | `#0F3D32` | Identidade principal |
| Verde luminoso | `#00D38A` | Destaque tecnológico |
| Branco neutro | `#F5F7F6` | Base clara e legibilidade |

As variantes planas recorrem também a `#00865D`, `#87F2CE` e `#B3E8D8` como tons auxiliares, sem alterar a paleta institucional. A seleção das cores funcionais da interface será efetuada na prototipagem, considerando contraste, estados de interação e acessibilidade.

## 5. Recursos e aplicação

Os ficheiros SVG são a base editável dos recursos gráficos. As exportações PNG possuem transparência quando aplicável. As versões claras e escuras destinam-se aos fundos correspondentes e as monocromáticas a contextos em que a reprodução cromática não é adequada. O símbolo isolado destina-se a espaços reduzidos. Os ícones quadrados e as camadas separadas de fundo e primeiro plano constituem recursos preliminares, não recursos Android já integrados.

Consultar o [manual de identidade visual](branding/brand-guidelines.md) para a descrição dos ficheiros e normas de aplicação.

## 6. Relação com a interface e os requisitos

A proposta de interface clara privilegia superfícies brancas ou neutras com acentos verdes. A interface escura deverá utilizar superfícies grafite neutras, evitando fundos integralmente esmeralda. A legibilidade e a consistência são prioritárias em relação a efeitos decorativos. Estas orientações complementam os requisitos de usabilidade e apresentação da especificação de requisitos e não alteram as funcionalidades, os modelos de dados ou o contrato REST.

## 7. Validação e limitações

Os SVG foram validados quanto à estrutura XML e renderizados em PNG. A prancha de variantes foi inspecionada visualmente. A revisão da fidelidade gráfica, a abertura em ferramentas de edição, o comportamento em tamanhos reduzidos, o recorte dos ícones adaptativos e os contrastes da interface devem ser confirmados antes da utilização definitiva. Não foi realizada pesquisa de anterioridade de marca, nem validação de impressão ou gravação física.

A próxima etapa consiste na definição da navegação e prototipagem da interface. Nesta etapa não foram alterados ficheiros Kotlin, layouts Android, recursos do launcher ou componentes do backend.
