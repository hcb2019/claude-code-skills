# Protótipo de UI

Gere **várias variações de UI radicalmente diferentes** em uma única rota, alternáveis a partir de uma barra flutuante inferior. O usuário alterna entre variantes no navegador, escolhe uma (ou pega partes de cada), e joga o resto fora.

Se a pergunta for sobre lógica/estado em vez de como algo deve parecer — ramo errado. Use [LOGIC.md](LOGIC.md).

## Quando este é o formato certo

- "Como esta página deveria parecer?"
- "Quero ver algumas opções para este dashboard antes de decidir."
- "Tenta um layout diferente para a tela de configurações."
- Qualquer momento em que o usuário passaria um dia escolhendo entre três mockups vagos na cabeça.

## Dois sub-formatos — prefira fortemente o sub-formato A

Um protótipo de UI é muito mais fácil de julgar quando está **se esbarrando no resto do app** — header real, sidebar real, dados reais, densidade real. Uma rota descartável sozinha é um vácuo: toda variante parece boa isoladamente. Prefira por padrão o sub-formato A sempre que houver uma página existente plausível para hospedar as variantes. Só recorra ao sub-formato B se o protótipo genuinamente não tiver um lar próximo.

### Sub-formato A — ajuste em uma página existente (preferido)

A rota já existe. As variantes são renderizadas **na mesma rota**, controladas por um parâmetro de URL `?variant=`. O data fetching, params e auth existentes permanecem — apenas a renderização troca. Este é o padrão; escolha-o a menos que haja uma razão específica para não fazê-lo.

Se o protótipo for para algo que ainda não tem uma página mas *naturalmente viveria dentro de uma* (uma nova seção do dashboard, um novo card na tela de configurações, um novo passo em um fluxo existente) — ainda é sub-formato A. Monte as variantes dentro da página hospedeira.

### Sub-formato B — uma nova página (último recurso)

Use apenas quando a coisa sendo prototipada genuinamente não tem página existente para viver dentro — ex: uma superfície de nível superior totalmente nova, ou um fluxo que não pode ser embutido em lugar sensato algum.

Crie uma **rota descartável** seguindo qualquer convenção de roteamento que o projeto já usa — não invente uma nova estrutura de nível superior. Nomeie para que seja obviamente um protótipo (ex: inclua a palavra `prototype` no caminho ou nome do arquivo). Mesmo padrão `?variant=`.

Antes de se comprometer com o sub-formato B, faça uma verificação de sanidade: realmente não existe página existente onde isso poderia ser embutido? Uma rota vazia esconde problemas de design que uma rota povoada exporia.

Em ambos os sub-formatos a barra flutuante inferior é idêntica.

## Processo

### 1. Declare a pergunta e escolha N

Padrão: **3 variantes**. Mais de 5 deixa de ser radicalmente diferente e vira ruído — limite máximo aí.

Escreva o plano em uma linha, na localização do protótipo ou em um comentário no topo do arquivo:

> "Três variantes da página de configurações, alternáveis via `?variant=`, na rota existente `/settings`."

Isso funciona seja o usuário aqui para dar feedback ou não.

### 2. Gere variantes radicalmente diferentes

Rascunhe cada variante. Cada uma deve atender a:

- O propósito da página e os dados aos quais tem acesso.
- A biblioteca de componentes / sistema de estilo do projeto (TailwindCSS, shadcn, MUI, CSS puro, qualquer que seja).
- Um nome de componente exportado claro, ex: `VarianteA`, `VarianteB`, `VarianteC`.

As variantes devem ser **estruturalmente diferentes** — layout diferente, hierarquia de informação diferente, affordance primária diferente, não apenas cores diferentes. Três grids de cards levemente ajustados não é um protótipo de UI, é papel de parede. Se dois rascunhos ficarem muito similares, refaça um com orientação explícita de "não use grid de cards".

### 3. Conecte-as

Crie um único componente switcher na rota:

```tsx
// pseudo-código — adapte ao framework do projeto
const variant = searchParams.get('variant') ?? 'A';
return (
  <>
    {variant === 'A' && <VarianteA {...data} />}
    {variant === 'B' && <VarianteB {...data} />}
    {variant === 'C' && <VarianteC {...data} />}
    <PrototypeSwitcher variants={['A','B','C']} current={variant} />
  </>
);
```

Para sub-formato A (página existente): mantenha todo o data fetching existente acima do switcher; apenas a subárvore renderizada muda por variante.

Para sub-formato B (nova página): a rota descartável em `/prototype/<nome>` monta o mesmo switcher.

### 4. Construa o switcher flutuante

Uma pequena barra de posição fixa no centro-inferior da tela com três peças:

- **Seta esquerda** — alterna para a variante anterior (circular).
- **Label da variante** — mostra a chave da variante atual e, se a variante exportar um nome, esse nome também. ex: `B — Layout com sidebar`.
- **Seta direita** — alterna para frente (circular).

Comportamento:

- Clicar em uma seta atualiza o parâmetro de URL (use o router do framework — `router.replace` no Next, `navigate` no React Router, etc) para que a variante seja compartilhável e estável em reload.
- Teclado: teclas `←` e `→` também alternam. Não intercepte teclas de seta quando um `<input>`, `<textarea>` ou `[contenteditable]` estiver focado.
- Visualmente distinto da página (ex: pílula de alto contraste, sombra sutil) para que seja obviamente não parte do design sendo avaliado.
- Oculto em builds de produção — controle com `process.env.NODE_ENV !== 'production'` ou verificação equivalente, para que um merge acidental de protótipo não envie a barra para usuários.

Coloque o switcher em um único componente compartilhado para que ambos os sub-formatos possam reutilizá-lo. Posicione-o onde a UI compartilhada vive no projeto.

### 5. Entregue

Mostre a URL (e as chaves `?variant=`). O usuário alternará quando puder. O feedback interessante geralmente é **"Quero o header do B com a sidebar do C"** — esse é o design que eles realmente querem.

### 6. Capture a resposta e limpe

Quando uma variante tiver vencido, anote qual e por quê (mensagem de commit, ADR, issue, ou um `NOTAS.md` ao lado do protótipo se estiver rodando AFK e o usuário ainda não respondeu). Então:

- **Sub-formato A** — delete as variantes perdedoras e o switcher; incorpore a vencedora na página existente.
- **Sub-formato B** — promova a variante vencedora para uma rota real, delete a rota descartável e o switcher.

Não deixe componentes de variante ou o switcher espalhados. Eles apodrecem rápido e confundem o próximo leitor.

## Anti-padrões

- **Variantes que diferem apenas em cor ou texto.** Isso é um ajuste, não um protótipo. Variantes reais discordam sobre estrutura.
- **Compartilhar código demais entre variantes.** Um `<Header>` compartilhado é ok; um `<Layout>` compartilhado derrota o propósito. Cada variante deve ser livre para jogar fora o layout.
- **Conectar variantes a mutações reais.** Protótipos somente leitura são adequados. Se uma variante precisa modificar algo, aponte para um stub — a pergunta é "como isso deveria parecer", não "o backend funciona".
- **Promover o protótipo diretamente para produção.** O código da variante foi escrito sob restrições de protótipo (sem testes, tratamento de erro mínimo). Reescreva adequadamente ao incorporar.
