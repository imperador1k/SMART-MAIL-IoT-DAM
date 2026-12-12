# Normas de desenvolvimento

## Orientações técnicas e académicas

O desenvolvimento deve respeitar as [regras de avaliação de DAM](docs/references/dam-assessment-rules.md) e os conteúdos lecionados em Desenvolvimento de Aplicações Móveis. A síntese identifica a fonte documental original e estabelece a correspondência entre as exigências académicas e as funcionalidades previstas. A rastreabilidade detalhada encontra-se na [especificação de requisitos](docs/02-requirements.md).

Privilegiam-se soluções simples, coerentes com o problema e justificadas tecnicamente, recorrendo a Kotlin, XML e Data Binding. Tecnologias complementares devem ser fundamentadas. Não é autorizada a utilização de Firebase ou equivalente no âmbito de DAM.

## Convenções de escrita e código

- Interface, mensagens, comentários, sumários KDoc e documentação em português de Portugal.
- Identificadores do código e nomes técnicos de ficheiros em inglês. Classes em PascalCase, funções e variáveis em lowerCamelCase e recursos Android em snake_case.
- Código formatado, com comentários relevantes que expliquem a finalidade e as decisões, evitando repetições da própria instrução.
- Linguagem académica, clara e objetiva, na perspetiva da equipa de desenvolvimento. Preferir construções impessoais ou a primeira pessoa do plural. Evitar instruções de uma entidade externa dirigidas à equipa. Distinguir decisões preliminares, trabalho realizado e validações pendentes. Evitar travessões longos e dois pontos desnecessários na prosa, preservando a sintaxe das linguagens e formatos utilizados.
- Textos da interface definidos nos recursos Android sempre que adequado.

## Processo de desenvolvimento

Cada tarefa deve possuir um objetivo claro, um responsável e critérios de aceitação. O trabalho será organizado por funcionalidades através de GitHub Issues e de um quadro Kanban, com revisão cruzada quando pertinente.

Antes de integrar uma alteração, o responsável deve compreender o código, validar a compilação, executar os testes pertinentes, registar os resultados reais e atualizar a documentação afetada. O commit deve corresponder a uma alteração coerente e ter uma mensagem descritiva em português de Portugal. Os contributos individuais devem refletir trabalho efetivamente realizado.

## Documentação contínua

Cada commit significativo deve atualizar o diário de desenvolvimento e os documentos técnicos relevantes. Devem ser registados o objetivo, as alterações, a fundamentação, os testes e as limitações. Os diagramas devem responder a uma necessidade concreta e permanecer consistentes com o código. Decisões arquitetónicas relevantes podem ser registadas em documentos ADR. A documentação Markdown servirá de base aos relatórios académicos posteriores.

## Segurança, privacidade e referências

Não publicar palavras-passe, tokens, chaves privadas, ficheiros de assinatura, configurações locais sensíveis ou documentos com dados pessoais desnecessários. Validar os dados e as permissões no servidor, tratar falhas da API e manter a comunicação protegida em ambiente de avaliação.

Referenciar as bibliotecas e o código de terceiros e registar a utilização de IA de acordo com as orientações académicas. A assistência por IA não substitui o trabalho, a compreensão do código, a execução de testes nem a nossa responsabilidade pelo projeto.
