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
