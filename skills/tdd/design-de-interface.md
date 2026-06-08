# Design de Interface para Testabilidade

Boas interfaces tornam o teste natural:

1. **Aceite dependências, não as crie**

   ```typescript
   // Testável
   function processarPedido(pedido, gatewayPagamento) {}

   // Difícil de testar
   function processarPedido(pedido) {
     const gateway = new StripeGateway();
   }
   ```

2. **Retorne resultados, não produza efeitos colaterais**

   ```typescript
   // Testável
   function calcularDesconto(carrinho): Desconto {}

   // Difícil de testar
   function aplicarDesconto(carrinho): void {
     carrinho.total -= desconto;
   }
   ```

3. **Superfície pequena**
   - Menos métodos = menos testes necessários
   - Menos parâmetros = configuração de teste mais simples
