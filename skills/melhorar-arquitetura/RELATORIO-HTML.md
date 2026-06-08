# Formato do Relatório HTML

A revisão arquitetural é renderizada como um único arquivo HTML autocontido no diretório temporário do SO. Tailwind e Mermaid vêm de CDNs. Mermaid lida com diagramas em forma de grafo de forma confiável; divs artesanais e SVG inline lidam com os visuais mais editoriais (diagramas de massa, seções transversais). Misture os dois — não dependa do Mermaid para tudo, começará a parecer genérico.

## Scaffold

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="utf-8" />
    <title>Revisão de arquitetura — {{nome do repo}}</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script type="module">
      import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11/dist/mermaid.esm.min.mjs";
      mermaid.initialize({ startOnLoad: true, theme: "neutral", securityLevel: "loose" });
    </script>
    <style>
      /* pequena camada customizada para coisas que o Tailwind não cobre bem:
         linhas tracejadas de costura, pontas de seta com aparência artesanal, etc. */
      .seam { stroke-dasharray: 4 4; }
      .leak { stroke: #dc2626; }
      .deep { background: linear-gradient(135deg, #0f172a, #1e293b); }
    </style>
  </head>
  <body class="bg-stone-50 text-slate-900 font-sans">
    <main class="max-w-5xl mx-auto px-6 py-12 space-y-12">
      <header>...</header>
      <section id="candidates" class="space-y-10">...</section>
      <section id="top-recommendation">...</section>
    </main>
  </body>
</html>
```

## Cabeçalho

Nome do repo, data e uma legenda compacta: caixa sólida = módulo, linha tracejada = costura, seta vermelha = vazamento, caixa escura grossa = módulo profundo. Sem parágrafo introdutório — direto aos candidatos.

## Card de candidato

Os diagramas carregam o peso. A prosa é esparsa, simples e usa os termos do glossário ([LINGUAGEM.md](LINGUAGEM.md)) sem cerimônia.

Cada candidato é um `<article>`:

- **Título** — curto, nomeia o aprofundamento (ex: "Colapsar o pipeline de entrada de Pedidos").
- **Linha de badges** — força da recomendação (`Forte` = esmeralda, `Vale explorar` = âmbar, `Especulativo` = slate), mais uma tag para a categoria de dependência (`em processo`, `substituível localmente`, `ports & adapters`, `mock`).
- **Arquivos** — lista monoespaçada, `font-mono text-sm`.
- **Diagrama Antes / Depois** — a peça central. Duas colunas, lado a lado. Veja padrões abaixo.
- **Problema** — uma frase. O que dói.
- **Solução** — uma frase. O que muda.
- **Ganhos** — bullets, ≤6 palavras cada. ex: "Testes atingem uma interface", "Lógica de precificação para de vazar", "Deletar 4 wrappers rasos".
- **Alerta de ADR** (se aplicável) — uma linha em uma caixa tingida de âmbar.

Sem parágrafos de explicação. Se o diagrama precisa de um parágrafo para ser entendido, redesenhe o diagrama.

## Padrões de diagrama

Escolha o padrão que se encaixa no candidato. Misture-os. Não faça todo diagrama parecer igual — variedade é parte do ponto.

### Grafo Mermaid (coringa para dependências / fluxo de chamada)

Use um `flowchart` ou `graph` Mermaid quando o ponto for "X chama Y chama Z, e olha a bagunça." Envolva em um card estilizado com Tailwind para não parecer paraquedista. Estilize com classDef para colorir arestas de vazamento em vermelho e o módulo profundo em escuro. Diagramas de sequência funcionam bem para "antes: 6 round-trips; depois: 1."

```html
<div class="rounded-lg border border-slate-200 bg-white p-4">
  <pre class="mermaid">
    flowchart LR
      A[OrderHandler] --> B[OrderValidator]
      B --> C[OrderRepo]
      C -.leak.-> D[PricingClient]
      classDef leak stroke:#dc2626,stroke-width:2px;
      class C,D leak
  </pre>
</div>
```

### Caixas-e-setas artesanais (quando o layout do Mermaid luta com você)

Módulos como `<div>`s com bordas e labels. Setas como elementos SVG inline `<line>` ou `<path>` posicionados absolutamente sobre um container relativo. Use quando quiser que o diagrama "depois" pareça uma caixa de borda grossa com internos acinzentados — Mermaid não renderiza isso com o peso certo.

### Seção transversal (bom para superficialidade em camadas)

Empilhe faixas horizontais (`h-12 border-l-4`) para mostrar camadas que uma chamada atravessa. Antes: 6 camadas finas cada uma não fazendo nada. Depois: 1 faixa grossa rotulada com a responsabilidade consolidada.

### Diagrama de massa (bom para "interface tão larga quanto implementação")

Dois retângulos por módulo — um para área de superfície da interface, um para implementação. Antes: retângulo da interface é quase tão alto quanto o retângulo da implementação (raso). Depois: retângulo da interface é baixo, retângulo da implementação é alto (profundo).

### Colapso de grafo de chamada

Antes: uma árvore de chamadas de função renderizada como caixas aninhadas. Depois: a mesma árvore colapsada em uma caixa, com as chamadas agora internas mostradas esmaecidas dentro dela.

## Orientação de estilo

- Incline-se ao editorial, não dashboard corporativo. Espaçamento generoso. Serif opcional para cabeçalhos (`font-serif` funciona bem com stone/slate).
- Cor com moderação: um accent (esmeralda ou índigo) mais vermelho para vazamento e âmbar para avisos.
- Mantenha diagramas com ~320px de altura para que antes/depois fique confortável lado a lado sem scroll.
- Use `text-xs uppercase tracking-wider` para labels de módulo dentro de diagramas — devem parecer esquemáticos, não UI.
- Os únicos scripts são o CDN do Tailwind e o import ESM do Mermaid. O relatório é estático — sem código de app, sem interatividade além da renderização do Mermaid.

## Seção de recomendação principal

Um card maior. Nome do candidato, uma frase sobre o porquê, link âncora para seu card. Só isso.

## Tom

Português simples e conciso — mas os substantivos e verbos arquiteturais vêm direto de [LINGUAGEM.md](LINGUAGEM.md). Concisão não é desculpa para desviar.

**Use exatamente:** módulo, interface, implementação, profundidade, profundo, raso, costura, adaptador, alavancagem, localidade.

**Nunca substitua:** componente, serviço, unidade (por módulo) · API, assinatura (por interface) · fronteira (por costura) · camada, wrapper (por módulo, quando você quer dizer módulo).

**Frases que se encaixam no estilo:**

- "Módulo de entrada de Pedidos é raso — interface quase igual à implementação."
- "Precificação vaza através da costura."
- "Aprofunde: uma interface, um lugar para testar."
- "Dois adaptadores justificam a costura: HTTP em produção, em memória nos testes."

**Bullets de ganhos** nomeiam o ganho em termos do glossário: *"localidade: bugs se concentram em um módulo"*, *"alavancagem: uma interface, N pontos de chamada"*, *"interface encolhe; implementação absorve os wrappers"*. Não escreva *"mais fácil de manter"* ou *"código mais limpo"* — esses termos não estão no glossário e não merecem seu lugar.

Sem hesitação, sem enrolação, sem "vale notar que…". Se uma frase pode ser um bullet, transforme em bullet. Se um bullet pode ser cortado, corte. Se um termo não está em [LINGUAGEM.md](LINGUAGEM.md), busque um que esteja antes de inventar um novo.
