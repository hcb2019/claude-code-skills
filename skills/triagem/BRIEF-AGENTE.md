# Escrevendo Briefs de Agente

Um brief de agente é um comentário estruturado postado em uma issue do GitHub (ou Jira, GitLab) quando ela passa para `ready-for-agent`. É a especificação autoritativa com a qual um agente AFK vai trabalhar. O corpo e discussão originais da issue são contexto — o brief de agente é o contrato.

## Princípios

### Durabilidade sobre precisão

A issue pode ficar em `ready-for-agent` por dias ou semanas. O código vai mudar nesse meio tempo. Escreva o brief para que continue útil mesmo quando arquivos forem renomeados, movidos ou refatorados.

- **Faça** descrever interfaces, tipos e contratos comportamentais
- **Faça** nomear tipos específicos, assinaturas de funções ou formatos de config que o agente deve procurar ou modificar
- **Não** referencie caminhos de arquivo — eles ficam desatualizados
- **Não** referencie números de linha
- **Não** assuma que a estrutura de implementação atual permanecerá a mesma

### Comportamental, não procedural

Descreva **o que** o sistema deve fazer, não **como** implementar. O agente vai explorar o código do zero e tomar suas próprias decisões de implementação.

- **Bom:** "O tipo `SkillConfig` deve aceitar um campo opcional `agendamento` do tipo `CronExpression`"
- **Ruim:** "Abra src/types/skill.ts e adicione um campo agendamento na linha 42"
- **Bom:** "Quando um usuário executar `/triage` sem argumentos, deve ver um resumo das issues que precisam de atenção"
- **Ruim:** "Adicione um switch statement na função handler principal"

### Critérios de aceite completos

O agente precisa saber quando terminou. Todo brief de agente deve ter critérios de aceite concretos e testáveis. Cada critério deve ser independentemente verificável.

- **Bom:** "Executar `gh issue list --label needs-triage` retorna issues que passaram pela classificação inicial"
- **Ruim:** "A triagem deve funcionar corretamente"

### Fronteiras de escopo explícitas

Declare o que está fora do escopo. Isso previne que o agente faça gold-plating ou assuma coisas sobre funcionalidades adjacentes.

## Template

```markdown
## Brief do Agente

**Categoria:** bug / enhancement
**Resumo:** descrição de uma linha do que precisa acontecer

**Comportamento atual:**
Descreva o que acontece agora. Para bugs, este é o comportamento quebrado.
Para enhancements, este é o status quo sobre o qual a funcionalidade se constrói.

**Comportamento desejado:**
Descreva o que deve acontecer após o trabalho do agente estar completo.
Seja específico sobre casos limite e condições de erro.

**Interfaces-chave:**
- `NomeDoTipo` — o que precisa mudar e por quê
- `nomeDaFuncao()` tipo de retorno — o que atualmente retorna vs o que deveria retornar
- Formato de config — quaisquer novas opções de configuração necessárias

**Critérios de aceite:**
- [ ] Critério específico e testável 1
- [ ] Critério específico e testável 2
- [ ] Critério específico e testável 3

**Fora do escopo:**
- Coisa que NÃO deve ser alterada ou abordada nesta issue
- Funcionalidade adjacente que pode parecer relacionada mas é separada
```

## Exemplos

### Bom brief de agente (bug)

```markdown
## Brief do Agente

**Categoria:** bug
**Resumo:** Truncamento da descrição de skill corta no meio da palavra, produzindo saída quebrada

**Comportamento atual:**
Quando a descrição de uma skill excede 1024 caracteres, é truncada exatamente
nos 1024 caracteres independentemente dos limites de palavra. Isso produz descrições
que terminam no meio da palavra (ex: "Use quando o usuário quiser confi").

**Comportamento desejado:**
O truncamento deve quebrar no último limite de palavra antes dos 1024 caracteres
e anexar "..." para indicar truncamento.

**Interfaces-chave:**
- O campo `description` do tipo `SkillMetadata` — nenhuma mudança de tipo necessária,
  mas a lógica de validação/processamento que o popula precisa respeitar
  limites de palavra
- Qualquer função que lê o frontmatter do SKILL.md e extrai a descrição

**Critérios de aceite:**
- [ ] Descrições com menos de 1024 caracteres permanecem inalteradas
- [ ] Descrições com mais de 1024 caracteres são truncadas no último limite de
      palavra antes dos 1024 caracteres
- [ ] Descrições truncadas terminam com "..."
- [ ] O comprimento total incluindo "..." não excede 1024 caracteres

**Fora do escopo:**
- Alterar o limite de 1024 caracteres em si
- Suporte a descrições multilinha
```

### Bom brief de agente (enhancement)

```markdown
## Brief do Agente

**Categoria:** enhancement
**Resumo:** Adicionar suporte ao diretório `.out-of-scope/` para registrar
funcionalidades rejeitadas

**Comportamento atual:**
Quando uma solicitação de funcionalidade é rejeitada, a issue é fechada com label
`wontfix` e um comentário. Não há registro persistente da decisão ou raciocínio.
Solicitações similares futuras exigem que o mantenedor lembre ou busque a
discussão anterior.

**Comportamento desejado:**
Solicitações de funcionalidade rejeitadas devem ser documentadas em arquivos
`.out-of-scope/<conceito>.md` que capturam a decisão, raciocínio e links para
todas as issues que solicitaram a funcionalidade. Ao triar novas issues, esses
arquivos devem ser verificados por correspondências.

**Interfaces-chave:**
- Formato de arquivo Markdown em `.out-of-scope/` — cada arquivo deve ter um
  cabeçalho `# Nome do Conceito`, uma linha `**Decisão:**`, uma linha
  `**Razão:**` e uma lista `**Solicitações anteriores:**` com links para issues
- O fluxo de triagem deve ler todos os arquivos `.out-of-scope/*.md` cedo
  e comparar issues recebidas contra eles por similaridade de conceito

**Critérios de aceite:**
- [ ] Fechar uma funcionalidade como wontfix cria/atualiza um arquivo em `.out-of-scope/`
- [ ] O arquivo inclui a decisão, raciocínio e link para a issue fechada
- [ ] Se um arquivo `.out-of-scope/` correspondente já existe, a nova issue é
      anexada à sua lista "Solicitações anteriores" em vez de criar duplicata
- [ ] Durante a triagem, arquivos `.out-of-scope/` existentes são verificados e
      expostos quando uma nova issue corresponde a uma rejeição anterior

**Fora do escopo:**
- Correspondência automatizada (humano confirma a correspondência)
- Reabrir funcionalidades previamente rejeitadas
- Reports de bug (apenas rejeições de enhancement vão para `.out-of-scope/`)
```

### Brief de agente ruim

```markdown
## Brief do Agente

**Resumo:** Consertar o bug da triagem

**O que fazer:**
A coisa da triagem está quebrada. Olhe o arquivo principal e conserte.
A função por volta da linha 150 tem o problema.

**Arquivos para alterar:**
- src/triage/handler.ts (linha 150)
- src/types.ts (linha 42)
```

Isso é ruim porque:
- Sem categoria
- Descrição vaga ("a coisa da triagem está quebrada")
- Referencia caminhos de arquivo e números de linha que vão ficar desatualizados
- Sem critérios de aceite
- Sem fronteiras de escopo
- Sem descrição de comportamento atual vs desejado
