# 🧩 Modos do Copiloto (Ask, Plan, Agent, Study)

O Copiloto oferece diferentes **modos de interação**, permitindo que você escolha como quer trabalhar: desde **tirar dúvidas sem mexer no código**, até **planejar mudanças**, **gerar código completo** ou **aprender profundamente um assunto**.  
A ideia é simples: selecione o modo que combina com seu objetivo e ganhe **velocidade, clareza e controle**.

---

# ❓ Ask

Modo **Ask**: para esclarecer dúvidas, entender código ou conceitos **sem alterar nada no projeto**.

- Analisa arquivos, funções, logs ou stack traces.
- Explica problemas e soluções como um **mentor técnico**.
- Não modifica arquivos; apenas **lê, analisa e sugere**.

📄 **Prompt:** [prompts/prompt-ask.md](prompts/prompt-ask.md)

---

# 🧭 Plan

Modo **Plan**: ideal para **planejar mudanças maiores antes de tocar no código**.

- Divide o problema em etapas pequenas e revisáveis.
- Identifica **escopo, riscos, arquivos afetados e estratégia de testes**.
- Ajuda a validar a abordagem antes de implementar.
- Útil para **novas features ou alterações complexas**.

📄 **Prompt:** [prompts/prompt-plan.md](prompts/prompt-plan.md)

---

# 🤖 Agent

Modo **Agent** (ou AGENT CODE): para **gerar implementações completas** com qualidade de engenharia.

- Executa mudanças reais no projeto (backend + front, testes, arquivos múltiplos).
- Segue ciclo **A-P-I-V-F**: Descobrir, Planejar, Implementar, Verificar, Finalizar.
- Pode propor estrutura de arquivos e organizar o código de forma coerente.
- Pergunta apenas quando decisões críticas forem necessárias.

📄 **Prompt:** [prompts/prompt-agent.md](prompts/prompt-agent.md)

---

# 📚 Study

Modo **Study**: para **aprender de verdade**, com foco em conceitos, trade-offs e prática.

- Explica do **simples ao avançado**, com exemplos didáticos em Node/JS ou contexto relevante.
- Destaca **armadilhas comuns** e **quando usar/evitar** cada técnica.
- Inclui **checkpoints de compreensão** com perguntas rápidas.
- Funciona como um **tutor particular**, guiando raciocínio e prática.

📄 **Prompt:** [prompts/prompt-study.md](prompts/prompt-study.md)

---

# 🧠 Resumo mental rápido

| Modo  | Ícone | Objetivo principal                               |
| ----- | ----- | ------------------------------------------------ |
| Ask   | ❓    | Entender / esclarecer dúvidas                    |
| Plan  | 🧭    | Planejar antes de implementar                    |
| Agent | 🤖    | Gerar código completo / executar tarefas grandes |
| Study | 📚    | Aprendizado ativo / aprofundar conhecimento      |
