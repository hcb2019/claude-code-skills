# Design de Interface

Quando o usuário quiser explorar interfaces alternativas para um candidato de aprofundamento escolhido, use este padrão de sub-agentes paralelos. Baseado em "Design It Twice" (Ousterhout) — sua primeira ideia raramente é a melhor.

Usa o vocabulário em [LINGUAGEM.md](LINGUAGEM.md) — **módulo**, **interface**, **costura**, **adaptador**, **alavancagem**.

## Processo

### 1. Enquadre o espaço do problema

Antes de disparar sub-agentes, escreva uma explicação voltada ao usuário do espaço do problema para o candidato escolhido:

- As restrições que qualquer interface nova precisaria satisfazer
- As dependências nas quais se apoiaria, e em qual categoria se enquadram (veja [APROFUNDAMENTO.md](APROFUNDAMENTO.md))
- Um esboço de código ilustrativo aproximado para dar concretude às restrições — não uma proposta, apenas uma forma de tornar as restrições concretas

Mostre isso ao usuário, então imediatamente prossiga para o Passo 2. O usuário lê e pensa enquanto os sub-agentes trabalham em paralelo.

### 2. Dispare sub-agentes

Dispare 3+ sub-agentes em paralelo usando a ferramenta Agent. Cada um deve produzir uma interface **radicalmente diferente** para o módulo aprofundado.

Dê a cada sub-agente um brief técnico separado (caminhos de arquivo, detalhes de acoplamento, categoria de dependência de [APROFUNDAMENTO.md](APROFUNDAMENTO.md), o que fica atrás da costura). O brief é independente da explicação do espaço do problema voltada ao usuário no Passo 1. Dê a cada agente uma restrição de design diferente:

- Agente 1: "Minimize a interface — mire em 1–3 pontos de entrada no máximo. Maximize alavancagem por ponto de entrada."
- Agente 2: "Maximize flexibilidade — suporte muitos casos de uso e extensão."
- Agente 3: "Otimize para o chamador mais comum — torne o caso padrão trivial."
- Agente 4 (se aplicável): "Projete em torno de ports & adapters para dependências entre costuras."

Inclua tanto vocabulário de [LINGUAGEM.md](LINGUAGEM.md) quanto vocabulário do CONTEXT.md no brief para que cada sub-agente nomeie as coisas consistentemente com a linguagem de arquitetura e a linguagem de domínio do projeto.

Cada sub-agente produz:

1. Interface (tipos, métodos, parâmetros — mais invariantes, ordenação, modos de erro)
2. Exemplo de uso mostrando como chamadores a usam
3. O que a implementação esconde atrás da costura
4. Estratégia de dependência e adaptadores (veja [APROFUNDAMENTO.md](APROFUNDAMENTO.md))
5. Trade-offs — onde a alavancagem é alta, onde é fina

### 3. Apresente e compare

Apresente os designs sequencialmente para que o usuário possa absorver cada um, então compare-os em prosa. Contraste por **profundidade** (alavancagem na interface), **localidade** (onde a mudança se concentra) e **posicionamento da costura**.

Após comparar, dê sua própria recomendação: qual design você acha mais forte e por quê. Se elementos de designs diferentes se combinariam bem, proponha um híbrido. Seja opinativo — o usuário quer uma leitura forte, não um menu.
