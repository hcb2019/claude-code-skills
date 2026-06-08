---
name: handoff
description: Compacta a conversa atual em um documento de passagem de bastão para outro agente continuar o trabalho.
argument-hint: "Para que será usada a próxima sessão?"
---

Write a handoff document summarizing the current conversation so a new agent can continue the work. Save to the user's operating system temporary directory — not the current workspace.

Include a "suggested skills" section in the document, suggesting which skills the agent should invoke.

Do not duplicate content already captured in other artifacts (PRDs, plans, ADRs, issues, commits, diffs). Reference them by path or URL.

Remove any sensitive information such as API keys, passwords, or personally identifiable information (e.g., CPF, CNPJ).

If the user passed arguments, treat them as a description of the next session's focus and tailor the document accordingly.
