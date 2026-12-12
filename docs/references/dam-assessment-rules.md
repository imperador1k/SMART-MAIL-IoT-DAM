# Enquadramento e regras de avaliação de DAM

**Ano letivo** | 2026/2027  
**Curso** | Licenciatura em Engenharia Informática  
**Unidade curricular** | Desenvolvimento de Aplicações Móveis

## Fonte documental

Regras de Avaliação dos Trabalhos Práticos de Desenvolvimento de Aplicações Móveis, 3.º ano, 1.º semestre, ano letivo 2026/27. Documento de três páginas disponibilizado no âmbito da unidade curricular, com o nome `2026-2027_RegrasAvaliacaoDAM.pdf`.

A presente síntese estabelece a relação entre as orientações de avaliação e o desenvolvimento do SMART-MAIL-IoT. Não substitui o documento original nem eventuais indicações posteriores dos docentes.

## Orientações gerais

A avaliação assenta num trabalho de desenvolvimento móvel nativo, realizado por grupos de dois estudantes. A classificação mínima para aprovação é de 10 valores por estudante. O tema é livre e as funcionalidades devem constituir um conjunto coerente. A interface deve estar em português, podendo incluir outros idiomas. É recomendada a utilização de Kotlin e podem ser utilizadas ferramentas e bibliotecas complementares, desde que justificadas e devidamente referenciadas.

## Correspondência com o projeto

| Critério | Referência no documento original | Aplicação prevista no SMART-MAIL-IoT |
| --- | --- | --- |
| Desenvolvimento nativo e coerência funcional | Pág. 1 | Android com Kotlin, XML e Data Binding, centrado na monitorização e gestão de dispositivos |
| Interface em português | Pág. 1 | Recursos de texto e mensagens em português de Portugal |
| Utilização pertinente de hardware | Págs. 1 e 2 | Câmara para leitura de QR Code e localização por GPS, quando aplicável |
| Código de terceiros justificado e referenciado | Págs. 1 e 2 | Referências no código e informação académica na aplicação, com compreensão das bibliotecas utilizadas |
| Código formatado e comentado | Pág. 2 | Convenções descritas em `CONTRIBUTING.md` |
| GitHub e contributos individuais | Pág. 2 | Repositório público, histórico autêntico e contributos identificáveis |
| Informação académica acessível a partir do ecrã inicial | Pág. 2 | Identificação do curso, disciplina, ano letivo, número, nome e fotografia dos estudantes, bibliotecas e fontes de código de terceiros |
| Persistência local de dados necessários | Pág. 2 | Preferências e dados locais pertinentes, sem guardar palavras-passe em texto simples |
| Interação com API REST | Pág. 2 | Consumo da API própria através de Retrofit e Gson; dados de demonstração plausíveis; sem Firebase ou equivalente |
| Autenticação quando justificada | Pág. 2 | Autenticação de contas através da API, com JWT previsto |
| Validação de inserção e edição | Pág. 2 | Validação de formulários e operações de gestão |
| Validação de remoção | Pág. 2 | Confirmação e validação das operações de remoção ou revogação |
| Controlo de acesso | Pág. 2 | Verificação de propriedade e autorizações no servidor |
| Tratamento de erros | Pág. 2 | Mensagens adequadas perante dados inválidos, erros de execução e falhas de comunicação |
| Usabilidade | Pág. 2 | Navegação consistente, estados de interface e validação dos percursos de utilização |
| Publicação e disponibilidade | Pág. 3 | Publicação na Google Play através da conta disponibilizada pelos docentes e disponibilidade dos recursos durante a avaliação |

O desenvolvimento da API não é avaliado diretamente. A interação da aplicação móvel com a API integra, contudo, as tarefas exigidas. XML, Data Binding, Retrofit, JWT e PostgreSQL constituem escolhas técnicas do projeto e não exigências de utilização individual expressas no regulamento.

## Entrega e defesa

A entrega através da plataforma de e-learning inclui o código da aplicação, o APK e um relatório em PDF assinado digitalmente por cada estudante. Quando pertinente, o relatório deve indicar as credenciais das contas inicialmente disponibilizadas para avaliação. Essas credenciais não devem ser publicadas no repositório público.

O código da aplicação deve estar acessível num projeto público do GitHub e a aplicação deve ser publicada na Google Play. A defesa tem uma duração aproximada de 40 minutos e pode incluir questões técnicas e alterações ou implementação de funcionalidades em código.

## Rastreabilidade e validação

A correspondência detalhada com os requisitos identificados encontra-se na [especificação de requisitos](../02-requirements.md). As [normas de desenvolvimento](../../CONTRIBUTING.md) definem as convenções internas. A evidência de cumprimento será registada durante a implementação e os testes.

As soluções apresentadas nesta síntese são previstas. A sua inclusão não constitui evidência de implementação, publicação ou aprovação. A utilização de IA foi autorizada oralmente em aula, segundo a informação recolhida no contexto do projeto; essa indicação não consta expressamente do documento escrito de avaliação. A utilização deve ser transparente, mantendo a compreensão e responsabilidade pelo trabalho.
