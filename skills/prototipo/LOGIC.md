# Protótipo de Lógica

Um mini app de terminal interativo que deixa o usuário pilotar um modelo de estado manualmente. Use quando a pergunta for sobre **lógica de negócio, transições de estado ou formato de dados** — o tipo de coisa que parece razoável no papel mas só parece errada quando você a empurra por casos reais.

## Quando este é o formato certo

- "Não tenho certeza se esta máquina de estados trata o caso limite onde X depois Y."
- "Este modelo de dados realmente me deixa representar o caso onde..."
- "Quero sentir como a API deveria ser antes de escrevê-la."
- Qualquer coisa onde o usuário quer **apertar botões e ver o estado mudar**.

Se a pergunta for "como isso deveria parecer" — ramo errado. Use [UI.md](UI.md).

## Processo

### 1. Declare a pergunta

Antes de escrever código, anote qual modelo de estado e qual pergunta você está prototipando. Um parágrafo, no README do protótipo ou um comentário no topo do arquivo. Um protótipo de lógica que responde a pergunta errada é puro desperdício — torne a pergunta explícita para que possa ser verificada depois, seja o usuário acompanhando agora ou retornando AFK.

### 2. Escolha a linguagem

Use o que o projeto hospedeiro usa. Se o projeto não tem runtime óbvio (ex: um repo de documentação), pergunte.

Siga as convenções existentes do projeto para ferramentas — não adicione um novo gerenciador de pacotes ou runtime só para o protótipo.

### 3. Isole a lógica em um módulo portátil

Coloque a lógica real — a parte que está respondendo a pergunta — atrás de uma interface pequena e pura que poderia ser extraída e inserida no código real depois. A TUI ao redor é descartável; o módulo de lógica não deveria ser.

O formato certo depende da pergunta:

- **Um reducer puro** — `(state, action) => state`. Bom quando ações são eventos discretos e estado é um valor único.
- **Uma máquina de estados** — estados e transições explícitos. Bom quando "quais ações são permitidas agora" é parte da pergunta.
- **Um pequeno conjunto de funções puras** sobre um tipo de dados simples. Bom quando não há estado atual implícito — apenas transformações.
- **Uma classe ou módulo com superfície de métodos clara** quando a lógica genuinamente possui estado interno contínuo.

Escolha o formato que melhor se encaixa na pergunta que está sendo feita, *não* o que é mais fácil de conectar a uma TUI. Mantenha puro: sem I/O, sem código de terminal, sem `console.log` para fluxo de controle. A TUI importa e chama; nada flui na direção contrária.

É isso que torna o protótipo útil além de sua vida útil. Quando a pergunta for respondida, o reducer / máquina / conjunto de funções validado pode ser movido para o módulo real — o shell da TUI é deletado.

### 4. Construa a menor TUI que expõe o estado

Construa como uma **TUI leve** — a cada tick, limpe a tela (`console.clear()` / `print("\033[2J\033[H")` / equivalente) e re-renderize o quadro inteiro. O usuário deve sempre ver uma visão estável, não um scrollback sempre crescente.

Cada quadro tem duas partes, nesta ordem:

1. **Estado atual**, pretty-printed e amigável para diff (um campo por linha, ou JSON formatado). Use **negrito** para nomes de campo ou cabeçalhos de seção e **dim** para contexto menos importante (timestamps, IDs, valores derivados). Códigos ANSI nativos são adequados — `\x1b[1m` negrito, `\x1b[2m` dim, `\x1b[0m` reset. Não precisa de biblioteca de estilo a menos que uma já exista no projeto.
2. **Atalhos de teclado**, listados no final: `[a] adicionar usuário  [d] deletar usuário  [t] avançar relógio  [q] sair`. Negrito na tecla, dim na descrição, ou vice-versa — o que for mais legível.

Comportamento:

1. **Inicialize o estado** — um único objeto/struct em memória. Renderize o primeiro quadro no início.
2. **Leia uma tecla (ou uma linha)** por vez, despache para um handler que modifica o estado.
3. **Re-renderize** o quadro inteiro após cada ação — não faça append, substitua.
4. **Loop até sair.**

O quadro inteiro deve caber em uma tela.

### 5. Torne executável em um comando

Adicione um script ao task runner existente do projeto (`package.json` scripts, `Makefile`, `justfile`, `pyproject.toml`). O usuário deve executar `pnpm run <nome-do-prototipo>` ou equivalente — nunca precisar lembrar um caminho.

Se o projeto hospedeiro não tem task runner, apenas coloque o comando no topo do README do protótipo.

### 6. Entregue

Dê ao usuário o comando de execução. Eles pilotarão por conta própria; os momentos interessantes são quando dizem "espera, isso não deveria ser possível" ou "hmm, imaginei que X seria diferente" — esses são os bugs na *ideia*, que é o ponto central. Se quiserem novas ações adicionadas, adicione. Protótipos evoluem.

### 7. Capture a resposta

Quando o protótipo tiver cumprido seu papel, a resposta à pergunta é a única coisa que vale a pena guardar. Se o usuário estiver por perto, pergunte o que aprenderam. Se não, deixe um `NOTAS.md` ao lado do protótipo para que a resposta possa ser preenchida (ou preenchida por você, se você acompanhou a sessão) antes do protótipo ser deletado.

## Anti-padrões

- **Não adicione testes.** Um protótipo que precisa de testes não é mais um protótipo.
- **Não conecte ao banco de dados real.** Use um armazenamento em memória a menos que a pergunta seja especificamente sobre persistência. Se for um banco comum no Brasil como PostgreSQL, use um container Docker descartável com nome claro de "PROTOTIPO".
- **Não generalize.** Nada de "e se quisermos suportar X depois." O protótipo responde uma pergunta.
- **Não misture a lógica e a TUI.** Se o reducer / máquina de estados referencia `console.log`, prompts ou códigos de escape de terminal, não é mais portátil. Mantenha a TUI como um shell fino sobre um módulo puro.
- **Não envie o shell da TUI para produção.** O shell é otimizado para ser pilotado manualmente de um terminal. O módulo de lógica por trás dele é a parte que vale a pena manter.
