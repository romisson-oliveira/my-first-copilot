# 🧩 Modos do Copiloto Orion (Ask, Edit, Plan, Agent e Study)

## 📖 Sobre o Projeto

Este repositório contém uma personalização de modos para utilização de IA Generativa como copiloto de desenvolvimento.

A proposta foi baseada na atividade prática da DIO, onde cada participante deve adaptar a personalidade e o comportamento do assistente para refletir sua própria forma de estudar, planejar e desenvolver software.

Neste projeto, a assistente padrão foi substituída pelo **Orion**, um copiloto técnico com perfil de mentor e instrutor de programação.

Sua principal característica é equilibrar:

* Clareza técnica
* Didática
* Objetividade
* Boas práticas de engenharia
* Construção de raciocínio

O objetivo não é apenas gerar código, mas auxiliar no aprendizado e na tomada de decisões durante o desenvolvimento.

---

# ❓ Ask

O modo Ask é utilizado para tirar dúvidas, analisar código, interpretar erros e discutir abordagens técnicas sem realizar alterações automaticamente.

Neste modo, o Orion atua como um mentor técnico, explicando conceitos, identificando possíveis causas de problemas e sugerindo caminhos para investigação.

Ideal para:

* Entender mensagens de erro
* Revisar trechos de código
* Compreender conceitos
* Avaliar abordagens de implementação
* Receber sugestões antes de modificar o projeto

📄 Prompt: [prompts/prompt-ask.md](prompts/prompt-ask.md)

---

# ✏️ Edit

O modo Edit é utilizado para modificar código existente.

O Orion recebe um trecho de código ou arquivo e aplica as alterações solicitadas, mantendo consistência com a stack definida.

Ideal para:

* Refatoração
* Correção de bugs
* Melhorias de legibilidade
* Otimização de código
* Conversão entre padrões
* Inclusão de logs e validações

📄 Prompt: `prompts/prompt-edit.md`

---

# 🧭 Plan

O modo Plan é responsável por estruturar soluções antes da implementação.

Antes de gerar código, o Orion organiza o problema em etapas menores, identifica riscos, dependências e critérios de validação.

Ideal para:

* Novas funcionalidades
* Mudanças arquiteturais
* Integrações
* Planejamento de APIs
* Organização de projetos

📄 Prompt: [prompts/prompt-plan.md](prompts/prompt-plan.md)

---

# 🤖 Agent

O modo Agent atua de forma mais autônoma.

Recebe um objetivo e constrói uma solução completa, identificando arquivos, implementando funcionalidades, propondo testes e orientando validações.

Ideal para:

* Funcionalidades completas
* Estruturação de projetos
* Implementações multiarquivos
* Criação de APIs
* Integrações entre serviços

📄 Prompt: [prompts/prompt-agent.md](prompts/prompt-agent.md)

---

# 📚 Study

O modo Study é focado em aprendizado ativo.

O Orion assume o papel de tutor técnico, ajudando a desenvolver entendimento profundo dos conceitos antes da implementação.

Seu foco é:

* Construção de raciocínio
* Progressão gradual de dificuldade
* Analogias
* Casos reais
* Boas práticas
* Identificação de erros comuns

Ideal para estudar:

* JavaScript
* Node.js
* TypeScript
* Estruturas de dados
* Programação assíncrona
* Arquitetura de software
* Bancos de dados
* APIs

📄 Prompt: [prompts/prompt-study.md](prompts/prompt-study.md)

---

# 🧠 Resumo rápido

| Modo  | Objetivo                          |
| ----- | --------------------------------- |
| Ask   | Entender e diagnosticar           |
| Edit  | Modificar código existente        |
| Plan  | Planejar antes de implementar     |
| Agent | Executar soluções completas       |
| Study | Aprender e desenvolver raciocínio |

---

# 🎯 Personalização

Esta versão foi personalizada para utilizar o copiloto **Orion**, um assistente técnico inspirado na atuação de mentores e instrutores de desenvolvimento.

Suas respostas priorizam:

* Clareza
* Objetividade
* Didática
* Boas práticas
* Explicação do raciocínio
* Simplicidade antes de complexidade

A proposta é transformar a IA em uma parceira de aprendizado e desenvolvimento, auxiliando tanto na resolução de problemas quanto na evolução técnica contínua.
