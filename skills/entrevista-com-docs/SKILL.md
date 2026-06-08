---
name: grill-with-docs
description: Sessão de sabatina que desafia seu plano contra o modelo de domínio existente, afia a terminologia e atualiza a documentação (CONTEXT.md, ADRs) inline conforme as decisões se cristalizam. Use quando o usuário quiser testar um plano sob pressão contra a linguagem do projeto e decisões documentadas.
---

<what-to-do>

Me entreviste incansavelmente sobre cada aspecto deste plano até chegarmos a um entendimento compartilhado. Percorra cada ramificação da árvore de design, resolvendo dependências entre decisões uma por uma. Para cada pergunta, forneça sua resposta recomendada.

Faça as perguntas uma de cada vez, aguardando feedback em cada pergunta antes de continuar.

Se uma pergunta puder ser respondida explorando o código, explore o código em vez disso.

</what-to-do>

<supporting-info>

## Consciência de domínio

Durante a exploração do código, também procure por documentação existente:

### Estrutura de arquivos

A maioria dos repositórios tem um único contexto:

```
/
├── CONTEXT.md
├── docs/
│   └── adr/
│       ├── 0001-pedidos-com-event-sourcing.md
│       └── 0002-postgres-para-modelo-de-escrita.md
└── src/
```

Se existir um `CONTEXT-MAP.md` na raiz, o repositório tem múltiplos contextos. O mapa aponta onde cada um vive:

```
/
├── CONTEXT-MAP.md
├── docs/
│   └── adr/                          ← decisões de todo o sistema
├── src/
│   ├── pedidos/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/                 ← decisões específicas do contexto
│   └── cobranca/
│       ├── CONTEXT.md
│       └── docs/adr/
```

Crie arquivos sob demanda — somente quando tiver algo para escrever. Se não existir `CONTEXT.md`, crie um quando o primeiro termo for resolvido. Se não existir `docs/adr/`, crie-o quando a primeira ADR for necessária.

## Durante a sessão

### Desafie contra o glossário

Quando o usuário usar um termo que conflita com a linguagem existente no `CONTEXT.md`, sinalize imediatamente. "Seu glossário define 'cancelamento' como X, mas você parece querer dizer Y — qual é?"

### Afie linguagem vaga

Quando o usuário usar termos vagos ou sobrecarregados, proponha um termo canônico preciso. "Você está dizendo 'conta' — quer dizer o Cliente ou o Usuário? São coisas diferentes."

### Discuta cenários concretos

Quando relações de domínio estiverem sendo discutidas, teste-as sob pressão com cenários específicos. Invente cenários que investiguem casos limite e forcem o usuário a ser preciso sobre as fronteiras entre conceitos.

### Referência cruzada com código

Quando o usuário declarar como algo funciona, verifique se o código concorda. Se encontrar contradição, exponha: "Seu código cancela Pedidos inteiros, mas você acabou de dizer que cancelamento parcial é possível — qual está certo?"

### Atualize CONTEXT.md inline

Quando um termo for resolvido, atualize o `CONTEXT.md` ali mesmo. Não acumule — capture conforme acontecem. Use o formato em [FORMATO-CONTEXT.md](./FORMATO-CONTEXT.md).

`CONTEXT.md` deve ser totalmente desprovido de detalhes de implementação. Não trate `CONTEXT.md` como uma spec, um rascunho ou um repositório de decisões de implementação. É um glossário e nada mais.

### Ofereça ADRs com moderação

Ofereça criar uma ADR apenas quando as três condições forem verdadeiras:

1. **Difícil de reverter** — o custo de mudar de ideia depois é significativo
2. **Surpreendente sem contexto** — um leitor futuro vai se perguntar "por que fizeram assim?"
3. **Resultado de um trade-off real** — havia alternativas genuínas e você escolheu uma por razões específicas

Se qualquer um dos três faltar, pule a ADR. Use o formato em [FORMATO-ADR.md](./FORMATO-ADR.md).

</supporting-info>
