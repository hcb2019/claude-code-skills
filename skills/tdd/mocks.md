# Quando Mockar

Mocke apenas nas **fronteiras do sistema**:

- APIs externas (pagamento, email, etc.)
- Bancos de dados (às vezes — prefira DB de teste)
- Tempo/aleatoriedade
- Sistema de arquivos (às vezes)

Não mocke:

- Suas próprias classes/módulos
- Colaboradores internos
- Qualquer coisa que você controla

## Projetando para Mockabilidade

Nas fronteiras do sistema, projete interfaces que sejam fáceis de mockar:

**1. Use injeção de dependência**

Passe dependências externas como parâmetro em vez de criá-las internamente:

```typescript
// Fácil de mockar
function processarPagamento(pedido, clientePagamento) {
  return clientePagamento.cobrar(pedido.total);
}

// Difícil de mockar
function processarPagamento(pedido) {
  const cliente = new StripeClient(process.env.STRIPE_KEY);
  return cliente.cobrar(pedido.total);
}
```

**2. Prefira interfaces estilo SDK a buscadores genéricos**

Crie funções específicas para cada operação externa em vez de uma função genérica com lógica condicional:

```typescript
// BOM: Cada função é independentemente mockável
const api = {
  obterUsuario: (id) => fetch(`/usuarios/${id}`),
  obterPedidos: (usuarioId) => fetch(`/usuarios/${usuarioId}/pedidos`),
  criarPedido: (dados) => fetch('/pedidos', { method: 'POST', body: dados }),
};

// RUIM: Mockar exige lógica condicional dentro do mock
const api = {
  fetch: (endpoint, options) => fetch(endpoint, options),
};
```

A abordagem SDK significa:
- Cada mock retorna um formato específico
- Sem lógica condicional na configuração do teste
- Mais fácil ver quais endpoints um teste exercita
- Segurança de tipos por endpoint

> Exemplo brasileiro: Para gateways de pagamento como Mercado Pago, PagSeguro ou PIX, modele cada operação como função específica (`criarCobrancaPix`, `estornarPagamento`) em vez de um `fetch` genérico.
