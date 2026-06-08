---
name: triage
description: Triagem de issues através de uma máquina de estados guiada por papéis de triagem. Use quando o usuário quiser criar uma issue, triar issues, revisar bugs ou funcionalidades recebidas, preparar issues para um agente AFK ou gerenciar fluxo de issues.
---

# Triagem

Movimente issues no tracker de issues do projeto através de uma pequena máquina de estados de papéis de triagem.

Todo comentário ou issue postada no tracker de issues durante a triagem **deve** começar com este aviso:

```
> *Este conteúdo foi gerado por IA durante a triagem.*
```

## Documentos de referência

- [BRIEF-AGENTE.md](BRIEF-AGENTE.md) — como escrever briefs duráveis para agentes
- [FORA-DO-ESCOPO.md](FORA-DO-ESCOPO.md) — como funciona a base de conhecimento `.out-of-scope/`

## Papéis (Roles)

Dois papéis de **categoria**:

- `bug` — algo está quebrado
- `enhancement` — nova funcionalidade ou melhoria

Cinco papéis de **estado**:

- `needs-triage` — mantenedor precisa avaliar
- `needs-info` — aguardando mais informações do reporter
- `ready-for-agent` — totalmente especificada, pronta para agente AFK
- `ready-for-human` — precisa de implementação humana
- `wontfix` — não será executada

Toda issue triada deve carregar exatamente um papel de categoria e um papel de estado. Se papéis de estado conflitarem, sinalize e pergunte ao mantenedor antes de fazer qualquer outra coisa.

Estes são nomes canônicos de papéis — as strings reais de labels usadas no tracker de issues podem ser diferentes. O mapeamento deve ter sido fornecido a você — execute `/setup-matt-pocock-skills` se não.

Transições de estado: uma issue sem label normalmente vai para `needs-triage` primeiro; de lá move para `needs-info`, `ready-for-agent`, `ready-for-human` ou `wontfix`. `needs-info` retorna para `needs-triage` quando o reporter responde. O mantenedor pode sobrescrever a qualquer momento — sinalize transições que pareçam incomuns e pergunte antes de prosseguir.

## Invocação

O mantenedor invoca `/triage` e descreve o que quer em linguagem natural. Interprete a solicitação e aja. Exemplos:

- "Me mostra tudo que precisa da minha atenção"
- "Vamos ver a #42"
- "Move a #42 para ready-for-agent"
- "O que está pronto para os agentes pegarem?"

## Mostrar o que precisa de atenção

Consulte o tracker de issues e apresente três buckets, mais antigos primeiro:

1. **Sem label** — nunca triada.
2. **`needs-triage`** — avaliação em andamento.
3. **`needs-info` com atividade do reporter desde as últimas notas de triagem** — precisa de reavaliação.

Mostre contagens e um resumo de uma linha por issue. Deixe o mantenedor escolher.

## Triar uma issue específica

1. **Coletar contexto.** Leia a issue completa (corpo, comentários, labels, reporter, datas). Parseie quaisquer notas de triagem anteriores para não reperguntar questões resolvidas. Explore o código usando o glossário de domínio do projeto, respeitando ADRs na área. Leia `.out-of-scope/*.md` e exponha qualquer rejeição anterior que se pareça com esta issue.

2. **Recomendar.** Diga ao mantenedor sua recomendação de categoria e estado com justificativa, mais um breve resumo do código relevante para a issue. Aguarde orientação.

3. **Reproduzir (apenas bugs).** Antes de qualquer sabatina, tente a reprodução: leia os passos do reporter, traceje o código relevante, execute testes ou comandos. Reporte o que aconteceu — reprodução bem-sucedida com caminho de código, reprodução falha, ou detalhes insuficientes (um forte sinal de `needs-info`). Uma reprodução confirmada gera um brief de agente muito mais forte.

4. **Sabatinar (se necessário).** Se a issue precisar de mais detalhamento, execute uma sessão `/entrevista-com-docs`.

5. **Aplicar o resultado:**
   - `ready-for-agent` — poste um comentário de brief de agente ([BRIEF-AGENTE.md](BRIEF-AGENTE.md)).
   - `ready-for-human` — mesma estrutura de um brief de agente, mas observe por que não pode ser delegada (decisões de julgamento, acesso externo, decisões de design, teste manual).
   - `needs-info` — poste notas de triagem (template abaixo).
   - `wontfix` (bug) — explicação educada, então feche.
   - `wontfix` (enhancement) — escreva em `.out-of-scope/`, referencie em um comentário, então feche ([FORA-DO-ESCOPO.md](FORA-DO-ESCOPO.md)).
   - `needs-triage` — aplique o papel. Comentário opcional se houver progresso parcial.

## Sobrescrita rápida de estado

Se o mantenedor disser "move #42 para ready-for-agent", confie e aplique o papel diretamente. Confirme o que você está prestes a fazer (mudanças de papel, comentário, fechamento), então aja. Pule a sabatina. Se mover para `ready-for-agent` sem sessão de sabatina, pergunte se querem escrever um brief de agente.

## Template de needs-info

```markdown
## Notas de Triagem

**O que já estabelecemos:**

- ponto 1
- ponto 2

**O que ainda precisamos de você (@reporter):**

- pergunta 1
- pergunta 2
```

Capture tudo resolvido durante a sabatina em "o que já estabelecemos" para que o trabalho não seja perdido. As perguntas devem ser específicas e acionáveis, não "por favor forneça mais informações".

## Retomar uma sessão anterior

Se existirem notas de triagem anteriores na issue, leia-as, verifique se o reporter respondeu alguma pergunta pendente e apresente um quadro atualizado antes de continuar. Não repergunte questões resolvidas.
