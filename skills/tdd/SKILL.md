---
name: tdd
description: Desenvolvimento orientado a testes com loop red-green-refactor. Use quando o usuário quiser construir funcionalidades ou corrigir bugs usando TDD, mencionar "red-green-refactor", quiser testes de integração ou solicitar desenvolvimento test-first.
---

# Desenvolvimento Orientado a Testes

## Filosofia

**Princípio fundamental**: Testes devem verificar comportamento através de interfaces públicas, não detalhes de implementação. O código pode mudar completamente; os testes não deveriam.

**Bons testes** são no estilo integração: exercitam caminhos de código reais através de APIs públicas. Eles descrevem *o que* o sistema faz, não *como* ele faz. Um bom teste se lê como uma especificação — "usuário pode fazer checkout com carrinho válido" diz exatamente qual capacidade existe. Esses testes sobrevivem a refatorações porque não se importam com a estrutura interna.

**Testes ruins** são acoplados à implementação. Eles mockam colaboradores internos, testam métodos privados ou verificam por meios externos (como consultar um banco de dados diretamente em vez de usar a interface). O sinal de alerta: seu teste quebra quando você refatora, mas o comportamento não mudou. Se você renomeia uma função interna e os testes falham, esses testes estavam testando implementação, não comportamento.

Veja [testes.md](testes.md) para exemplos e [mocks.md](mocks.md) para diretrizes de mocking.

## Anti-Padrão: Fatias Horizontais

**NÃO escreva todos os testes primeiro, depois toda a implementação.** Isso é "fatiamento horizontal" — tratar RED como "escrever todos os testes" e GREEN como "escrever todo o código."

Isso produz **testes ruins**:

- Testes escritos em lote testam comportamento *imaginado*, não comportamento *real*
- Você acaba testando o *formato* das coisas (estruturas de dados, assinaturas de funções) em vez de comportamento voltado ao usuário
- Testes se tornam insensíveis a mudanças reais — passam quando o comportamento quebra, falham quando o comportamento está correto
- Você ultrapassa seus faróis, se comprometendo com estrutura de teste antes de entender a implementação

**Abordagem correta**: Fatias verticais via tracer bullets. Um teste → uma implementação → repita. Cada teste responde ao que você aprendeu do ciclo anterior. Como você acabou de escrever o código, sabe exatamente qual comportamento importa e como verificá-lo.

```
ERRADO (horizontal):
  RED:   test1, test2, test3, test4, test5
  GREEN: impl1, impl2, impl3, impl4, impl5

CERTO (vertical):
  RED→GREEN: test1→impl1
  RED→GREEN: test2→impl2
  RED→GREEN: test3→impl3
  ...
```

## Fluxo de Trabalho

### 1. Planejamento

Ao explorar o código, use o glossário de domínio do projeto para que os nomes dos testes e o vocabulário das interfaces correspondam à linguagem do projeto, e respeite as ADRs na área em que está atuando.

Antes de escrever qualquer código:

- [ ] Confirme com o usuário quais mudanças de interface são necessárias
- [ ] Confirme com o usuário quais comportamentos testar (priorize)
- [ ] Identifique oportunidades para [módulos profundos](modulos-profundos.md) (interface pequena, implementação profunda)
- [ ] Projete interfaces para [testabilidade](design-de-interface.md)
- [ ] Liste os comportamentos a testar (não passos de implementação)
- [ ] Obtenha aprovação do usuário sobre o plano

Pergunte: "Como a interface pública deveria ser? Quais comportamentos são mais importantes testar?"

**Você não pode testar tudo.** Confirme com o usuário exatamente quais comportamentos mais importam. Foque o esforço de teste nos caminhos críticos e lógica complexa, não em cada caso limite possível.

### 2. Tracer Bullet

Escreva UM teste que confirma UMA coisa sobre o sistema:

```
RED:   Escreva teste para o primeiro comportamento → teste falha
GREEN: Escreva código mínimo para passar → teste passa
```

Este é seu tracer bullet — prova que o caminho funciona ponta a ponta.

### 3. Loop Incremental

Para cada comportamento restante:

```
RED:   Escreva próximo teste → falha
GREEN: Código mínimo para passar → passa
```

Regras:

- Um teste por vez
- Apenas código suficiente para passar no teste atual
- Não antecipe testes futuros
- Mantenha testes focados em comportamento observável

### 4. Refatorar

Após todos os testes passarem, procure [candidatos a refatoração](refatoracao.md):

- [ ] Extrair duplicação
- [ ] Aprofundar módulos (mover complexidade para trás de interfaces simples)
- [ ] Aplicar princípios SOLID onde natural
- [ ] Considerar o que o código novo revela sobre o código existente
- [ ] Executar testes após cada passo de refatoração

**Nunca refatore durante o RED.** Chegue ao GREEN primeiro.

## Checklist por Ciclo

```
[ ] Teste descreve comportamento, não implementação
[ ] Teste usa apenas interface pública
[ ] Teste sobreviveria a refatoração interna
[ ] Código é mínimo para este teste
[ ] Nenhuma funcionalidade especulativa adicionada
```
