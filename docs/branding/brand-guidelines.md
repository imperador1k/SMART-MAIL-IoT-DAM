# Manual de identidade visual

Versão 0.1 | 14 de dezembro de 2026  
Estado | Normas gráficas preliminares

## 1. Marca

A designação oficial é SMART-MAIL-IoT. Não se utiliza slogan. O monograma isométrico S/M e o lettering constituem os elementos centrais da marca. A referência selecionada encontra-se em [conceito gráfico](concepts/approved-concept.webp). A [prancha de variantes](brand-kit-preview.png) apresenta as reconstruções vetoriais planas.

## 2. Variantes disponíveis

| Recurso | Utilização |
| --- | --- |
| [logo-light.svg](logos/logo-light.svg) | Logótipo completo sobre fundos claros |
| [logo-dark.svg](logos/logo-dark.svg) | Logótipo completo sobre fundos escuros |
| [logo-monochrome.svg](logos/logo-monochrome.svg) | Reprodução a uma cor sobre fundo claro |
| [logo-monochrome-inverse.svg](logos/logo-monochrome-inverse.svg) | Reprodução a uma cor sobre fundo escuro |
| [symbol-light.svg](logos/symbol-light.svg) e [symbol-dark.svg](logos/symbol-dark.svg) | Símbolo isolado |
| [symbol-monochrome.svg](logos/symbol-monochrome.svg) e [symbol-monochrome-inverse.svg](logos/symbol-monochrome-inverse.svg) | Símbolo a uma cor |
| [app-icon-dark.svg](icons/app-icon-dark.svg) e [app-icon-light.svg](icons/app-icon-light.svg) | Ícones quadrados de referência, com fundo |
| [adaptive-foreground.svg](icons/adaptive-foreground.svg) e [adaptive-background.svg](icons/adaptive-background.svg) | Camadas de referência para futura configuração do ícone adaptativo Android |

Cada SVG tem uma exportação PNG com o mesmo nome base. Os ficheiros não dependem de fontes externas, pois o lettering é composto por contornos. Os SVG constituem os recursos de edição, não ficheiros XML VectorDrawable prontos a integrar. As camadas do ícone têm uma área de proteção preliminar; o recorte e as máscaras devem ser testados no Android Studio.

## 3. Utilização e proporções

Preservar a proporção original de cada recurso. Não esticar, comprimir, rodar, reorganizar os elementos ou substituir as letras por uma fonte convencional. Não acrescentar sombras, contornos ou efeitos luminosos às variantes planas. Usar o símbolo isolado quando a largura disponível não permitir a leitura do nome.

Como ponto de partida, prevê-se uma margem exterior mínima de um quarto da altura do símbolo e uma largura mínima de 240 px para o logótipo completo em ecrã. Para o símbolo isolado, prevê-se uma largura mínima de 32 px. São referências iniciais, sujeitas a validação em ecrãs e suportes reais, não limites comprovados experimentalmente. A impressão e a gravação no protótipo físico devem ser ensaiadas à escala pretendida.

## 4. Cores

| Cor institucional | HEX |
| --- | --- |
| Grafite | `#0B0F0E` |
| Esmeralda | `#0F3D32` |
| Verde luminoso | `#00D38A` |
| Branco neutro | `#F5F7F6` |

Tons auxiliares dos recursos gráficos planos: `#00865D` (verde para fundo claro), `#87F2CE` e `#B3E8D8` (planos claros para fundo escuro). As cores funcionais de avisos, erros, estados desativados e sucesso serão definidas na prototipagem. A cor não deve ser o único meio de comunicar um estado. O verde luminoso não deverá ser utilizado como texto pequeno sobre fundo branco sem verificação de contraste. Utilizar texto, ícones e estados com contraste suficiente.

## 5. Tipografia e interface

O lettering da marca é exclusivo do logótipo e não se destina a compor texto corrido. A família tipográfica da interface será escolhida na prototipagem, tendo em conta legibilidade, suporte de caracteres portugueses e licença de utilização. A apresentação deverá manter coerência entre os modos claro e escuro, sem recorrer a elementos decorativos que prejudiquem a utilização.

## 6. Proveniência e manutenção

A prancha selecionada resultou de exploração gráfica com IA generativa. Os recursos vetoriais constituem uma reconstrução assistida, a rever antes da integração. A referência original é mantida para rastreabilidade. As alterações significativas da marca devem ser registadas no diário de desenvolvimento e refletidas nos recursos aplicáveis. Não está reivindicado registo de marca, exclusividade jurídica ou validação de fabrico.
