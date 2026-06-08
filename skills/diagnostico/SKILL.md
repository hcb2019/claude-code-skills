---
name: diagnose
description: Loop disciplinado de diagnóstico para bugs difíceis e regressões de performance. Reproduzir → minimizar → hipotetizar → instrumentar → corrigir → teste de regressão. Use quando o usuário disser "diagnostica isso" / "debuga isso", reportar um bug, disser que algo está quebrado/falhando, ou descrever uma regressão de performance.
---

# Diagnosticar

Uma disciplina para bugs difíceis. Pule fases somente quando houver justificativa explícita.

Ao explorar o código, use o glossário de domínio do projeto para obter um modelo mental claro dos módulos relevantes e consulte as ADRs na área que está investigando.

## Fase 1 — Construir um loop de feedback

**Esta é a habilidade.** Todo o resto é mecânico. Se você tem um sinal de passa/falha rápido, determinístico e executável por agente para o bug, você encontrará a causa — bissecção, teste de hipóteses e instrumentação apenas consomem esse sinal. Se você não tem um, nenhuma quantidade de tempo olhando para o código vai te salvar.

Invista esforço desproporcional aqui. **Seja agressivo. Seja criativo. Recuse-se a desistir.**

### Formas de construir um — tente aproximadamente nesta ordem

1. **Teste falho** na costura que alcança o bug — unitário, integração, e2e.
2. **Script Curl / HTTP** contra um servidor de dev rodando.
3. **Invocação CLI** com uma entrada de fixture, fazendo diff do stdout contra um snapshot conhecido.
4. **Script de browser headless** (Playwright / Puppeteer) — controla a UI, faz asserts no DOM/console/rede.
5. **Reproduzir um trace capturado.** Salve uma requisição de rede / payload / log de eventos real em disco; reproduza-o pelo caminho de código isoladamente.
6. **Harness descartável.** Suba um subconjunto mínimo do sistema (um serviço, dependências mockadas) que exercita o caminho do bug com uma única chamada de função.
7. **Loop de propriedade / fuzz.** Se o bug for "às vezes a saída está errada", execute 1000 entradas aleatórias e procure o modo de falha.
8. **Harness de bissecção.** Se o bug apareceu entre dois estados conhecidos (commit, dataset, versão), automatize "iniciar no estado X, verificar, repetir" para poder rodar `git bisect run`.
9. **Loop diferencial.** Execute a mesma entrada na versão antiga vs nova (ou duas configurações) e faça diff das saídas.
10. **Script bash HITL (Human-in-the-Loop).** Último recurso. Se um humano precisa clicar, guie-o com `scripts/hitl-loop.template.sh` para que o loop ainda seja estruturado. A saída capturada é enviada de volta para você.

Construa o loop de feedback certo e o bug estará 90% corrigido.

### Iterar sobre o próprio loop

Trate o loop como um produto. Depois de ter um loop, pergunte:

- Posso torná-lo mais rápido? (Cache de setup, pular inicialização não relacionada, reduzir o escopo do teste.)
- Posso tornar o sinal mais nítido? (Asserção no sintoma específico, não "não crashou".)
- Posso torná-lo mais determinístico? (Fixar tempo, seed do RNG, isolar sistema de arquivos, congelar rede.)

Um loop instável de 30 segundos é pouco melhor que loop nenhum. Um loop determinístico de 2 segundos é um superpoder de debugging.

### Bugs não-determinísticos

O objetivo não é uma reprodução limpa, mas uma **taxa de reprodução mais alta**. Execute o gatilho em loop 100×, paralelize, adicione estresse, reduza janelas de tempo, injete sleeps. Um bug com 50% de flakiness é depurável; 1% não é — continue elevando a taxa até que seja depurável.

### Quando você genuinamente não consegue construir um loop

Pare e diga explicitamente. Liste o que você tentou. Peça ao usuário: (a) acesso ao ambiente que reproduz o bug, (b) um artefato capturado (arquivo HAR, log dump, core dump, gravação de tela com timestamps), ou (c) permissão para adicionar instrumentação temporária em produção. **Não** prossiga para hipóteses sem um loop.

Não avance para a Fase 2 até ter um loop em que você acredita.

## Fase 2 — Reproduzir

Execute o loop. Observe o bug aparecer.

Confirme:

- [ ] O loop produz o modo de falha que o **usuário** descreveu — não uma falha diferente que por acaso está próxima. Bug errado = correção errada.
- [ ] A falha é reprodutível em múltiplas execuções (ou, para bugs não-determinísticos, reprodutível com taxa alta o suficiente para depurar).
- [ ] Você capturou o sintoma exato (mensagem de erro, saída errada, lentidão) para que as fases posteriores possam verificar se a correção realmente o resolve.

Não prossiga até reproduzir o bug.

## Fase 3 — Hipotetizar

Gere **3–5 hipóteses ranqueadas** antes de testar qualquer uma delas. Gerar uma única hipótese ancora na primeira ideia plausível.

Cada hipótese deve ser **falseável**: declare a predição que ela faz.

> Formato: "Se <X> é a causa, então <mudar Y> fará o bug desaparecer / <mudar Z> o tornará pior."

Se você não consegue declarar a predição, a hipótese é um palpite — descarte ou refine.

**Mostre a lista ranqueada ao usuário antes de testar.** Eles frequentemente têm conhecimento de domínio que re-ranqueia instantaneamente ("acabamos de implantar uma mudança no #3"), ou conhecem hipóteses que já descartaram. Checkpoint barato, grande economia de tempo. Não bloqueie — prossiga com seu ranking se o usuário estiver ausente (AFK).

## Fase 4 — Instrumentar

Cada sonda deve mapear para uma predição específica da Fase 3. **Mude uma variável por vez.**

Preferência de ferramentas:

1. **Debugger / inspeção via REPL** se o ambiente suportar. Um breakpoint vale mais que dez logs.
2. **Logs direcionados** nas fronteiras que distinguem as hipóteses.
3. Nunca "logue tudo e faça grep".

**Marque cada log de debug** com um prefixo único, ex: `[DEBUG-a4f2]`. A limpeza no final vira um simples grep. Logs sem tag sobrevivem; logs com tag morrem.

**Branch de performance.** Para regressões de performance, logs geralmente são a abordagem errada. Em vez disso: estabeleça uma medição de baseline (harness de temporização, `performance.now()`, profiler, plano de query), depois faça bissecção. Meça primeiro, corrija depois.

## Fase 5 — Corrigir + teste de regressão

Escreva o teste de regressão **antes da correção** — mas apenas se houver uma **costura correta** para ele.

Uma costura correta é aquela onde o teste exercita o **padrão real do bug** como ele ocorre no ponto de chamada. Se a única costura disponível for muito rasa (teste de chamador único quando o bug precisa de múltiplos chamadores, teste unitário que não replica a cadeia que disparou o bug), um teste de regressão ali gera falsa confiança.

**Se não existe uma costura correta, isso em si é o achado.** Anote. A arquitetura do código está impedindo que o bug seja contido. Sinalize isso para a próxima fase.

Se existe uma costura correta:

1. Transforme a reprodução minimizada em um teste falho nessa costura.
2. Veja-o falhar.
3. Aplique a correção.
4. Veja-o passar.
5. Re-execute o loop de feedback da Fase 1 contra o cenário original (não-minimizado).

## Fase 6 — Limpeza + post-mortem

Obrigatório antes de declarar concluído:

- [ ] A reprodução original não reproduz mais (re-execute o loop da Fase 1)
- [ ] Teste de regressão passa (ou a ausência de costura está documentada)
- [ ] Toda instrumentação `[DEBUG-...]` removida (`grep` pelo prefixo)
- [ ] Protótipos descartáveis deletados (ou movidos para um local de debug claramente marcado)
- [ ] A hipótese que se mostrou correta está declarada na mensagem de commit / PR — para que o próximo debugger aprenda

**Depois pergunte: o que teria prevenido este bug?** Se a resposta envolver mudança arquitetural (nenhuma costura de teste adequada, chamadores emaranhados, acoplamento oculto), faça a passagem para a skill `/melhorar-arquitetura` com os detalhes específicos. Faça a recomendação **depois** que a correção estiver implementada, não antes — você tem mais informação agora do que quando começou.
