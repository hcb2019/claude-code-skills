---
name: improve-codebase-architecture
description: Encontra oportunidades de aprofundamento em um código, informado pela linguagem de domínio no CONTEXT.md e pelas decisões em docs/adr/. Use quando o usuário quiser melhorar a arquitetura, encontrar oportunidades de refatoração, consolidar módulos fortemente acoplados ou tornar o código mais testável e navegável por IA.
---

# Melhorar Arquitetura do Código

Exponha fricções arquiteturais e proponha **oportunidades de aprofundamento** — refatorações que transformam módulos rasos em módulos profundos. O objetivo é testabilidade e navegabilidade por IA.

## Glossário

Use estes termos exatamente em cada sugestão. Linguagem consistente é o ponto central — não desvie para "componente", "serviço", "API" ou "fronteira". Definições completas em [LINGUAGEM.md](LINGUAGEM.md).

- **Módulo** — qualquer coisa com uma interface e uma implementação (função, classe, pacote, slice).
- **Interface** — tudo que um chamador precisa saber para usar o módulo: tipos, invariantes, modos de erro, ordenação, configuração. Não apenas a assinatura de tipo.
- **Implementação** — o código interno.
- **Profundidade** — alavancagem na interface: muito comportamento atrás de uma interface pequena. **Profundo** = alta alavancagem. **Raso** = interface quase tão complexa quanto a implementação.
- **Costura** — onde uma interface vive; um lugar onde o comportamento pode ser alterado sem editar no local. (Use este termo, não "fronteira".)
- **Adaptador** — uma coisa concreta que satisfaz uma interface em uma costura.
- **Alavancagem** — o que os chamadores ganham com profundidade.
- **Localidade** — o que mantenedores ganham com profundidade: mudança, bugs, conhecimento concentrados em um lugar.

Princípios-chave (veja [LINGUAGEM.md](LINGUAGEM.md) para a lista completa):

- **Teste de deleção**: imagine deletar o módulo. Se a complexidade desaparece, era um repassador. Se a complexidade reaparece em N chamadores, estava se pagando.
- **A interface é a superfície de teste.**
- **Um adaptador = costura hipotética. Dois adaptadores = costura real.**

Esta skill é *informada* pelo modelo de domínio do projeto. A linguagem de domínio dá nomes a boas costuras; ADRs registram decisões que a skill não deve re-litigar.

## Processo

### 1. Explorar

Leia primeiro o glossário de domínio do projeto e quaisquer ADRs na área em que está atuando.

Então use a ferramenta Agent com `subagent_type=Explore` para percorrer o código. Não siga heurísticas rígidas — explore organicamente e note onde você experimenta fricção:

- Onde entender um conceito exige saltitar entre muitos módulos pequenos?
- Onde módulos são **rasos** — interface quase tão complexa quanto a implementação?
- Onde funções puras foram extraídas apenas para testabilidade, mas os bugs reais se escondem em como são chamadas (sem **localidade**)?
- Onde módulos fortemente acoplados vazam através de suas costuras?
- Quais partes do código estão não testadas, ou difíceis de testar através de sua interface atual?

Aplique o **teste de deleção** a qualquer coisa que você suspeite ser raso: deletar concentraria complexidade ou apenas a moveria? Um "sim, concentra" é o sinal que você quer.

### 2. Apresentar candidatos como relatório HTML

Escreva um arquivo HTML autocontido no diretório temporário do sistema operacional para que nada caia no repositório. Resolva o dir temp de `$TMPDIR`, fallback para `/tmp` (ou `%TEMP%` no Windows), e escreva em `<tmpdir>/revisao-arquitetura-<timestamp>.html` para que cada execução gere um arquivo novo. Abra para o usuário — `xdg-open <caminho>` no Linux, `open <caminho>` no macOS, `start <caminho>` no Windows — e diga o caminho absoluto.

O relatório usa **Tailwind via CDN** para layout e estilo, e **Mermaid via CDN** para diagramas onde um grafo/fluxo/sequência comunica a estrutura de forma confiável. Misture Mermaid com visuais CSS/SVG artesanais — use Mermaid quando relacionamentos são em forma de grafo (grafos de chamada, dependências, sequências), e divs/SVG artesanais quando quiser algo mais editorial (diagramas de massa, seções transversais, animações de colapso). Cada candidato recebe uma **visualização antes/depois**. Seja visual.

Para cada candidato, o mesmo template de antes, mas renderizado como um card:

- **Arquivos** — quais arquivos/módulos estão envolvidos
- **Problema** — por que a arquitetura atual está causando fricção
- **Solução** — descrição em linguagem simples do que mudaria
- **Benefícios** — explicados em termos de localidade e alavancagem, e como os testes melhorariam
- **Diagrama Antes / Depois** — lado a lado, desenhado artesanalmente, ilustrando a superficialidade e o aprofundamento
- **Força da recomendação** — um de `Forte`, `Vale explorar`, `Especulativo`, renderizado como badge

Termine o relatório com uma seção **Recomendação principal**: qual candidato você atacaria primeiro e por quê.

**Use vocabulário do CONTEXT.md para o domínio, e vocabulário de [LINGUAGEM.md](LINGUAGEM.md) para a arquitetura.** Se `CONTEXT.md` define "Pedido", fale sobre "o módulo de entrada de Pedidos" — não "o FooBarHandler", e não "o serviço de Pedido."

**Conflitos de ADR**: se um candidato contradiz uma ADR existente, só o apresente quando a fricção for real o suficiente para justificar revisitar a ADR. Marque claramente no card (ex: um alerta: *"contradiz ADR-0007 — mas vale reabrir porque…"*). Não liste toda refatoração teórica que uma ADR proíbe.

Veja [RELATORIO-HTML.md](RELATORIO-HTML.md) para o scaffold HTML completo, padrões de diagrama e orientação de estilo.

NÃO proponha interfaces ainda. Após o arquivo ser escrito, pergunte ao usuário: "Qual destes você gostaria de explorar?"

### 3. Loop de sabatina

Quando o usuário escolher um candidato, entre em uma conversa de sabatina. Percorra a árvore de design com ele — restrições, dependências, o formato do módulo aprofundado, o que fica atrás da costura, quais testes sobrevivem.

Efeitos colaterais acontecem inline conforme as decisões se cristalizam:

- **Nomeando um módulo aprofundado com um conceito que não está no `CONTEXT.md`?** Adicione o termo ao `CONTEXT.md` — mesma disciplina do `/entrevista-com-docs` (veja [FORMATO-CONTEXT.md](../entrevista-com-docs/FORMATO-CONTEXT.md)). Crie o arquivo sob demanda se não existir.
- **Afiando um termo vago durante a conversa?** Atualize o `CONTEXT.md` ali mesmo.
- **Usuário rejeita o candidato com uma razão sólida?** Ofereça uma ADR, enquadrada como: *"Quer que eu registre isso como ADR para que revisões de arquitetura futuras não sugiram de novo?"* Ofereça apenas quando a razão for realmente necessária para um explorador futuro evitar re-sugerir a mesma coisa — pule razões efêmeras ("não vale a pena agora") e auto-evidentes. Veja [FORMATO-ADR.md](../entrevista-com-docs/FORMATO-ADR.md).
- **Quer explorar interfaces alternativas para o módulo aprofundado?** Veja [DESIGN-DE-INTERFACE.md](DESIGN-DE-INTERFACE.md).
