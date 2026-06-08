# Bons e Maus Testes

## Bons Testes

**Estilo integração**: Testam através de interfaces reais, não mocks de partes internas.

```typescript
// BOM: Testa comportamento observável
test("usuário pode fazer checkout com carrinho válido", async () => {
  const carrinho = criarCarrinho();
  carrinho.adicionar(produto);
  const resultado = await checkout(carrinho, metodoPagamento);
  expect(resultado.status).toBe("confirmado");
});
```

Características:

- Testa comportamento que usuários/chamadores se importam
- Usa apenas API pública
- Sobrevive a refatorações internas
- Descreve O QUE, não COMO
- Uma asserção lógica por teste

## Maus Testes

**Testes de detalhe de implementação**: Acoplados à estrutura interna.

```typescript
// RUIM: Testa detalhes de implementação
test("checkout chama paymentService.process", async () => {
  const mockPagamento = jest.mock(servicoPagamento);
  await checkout(carrinho, pagamento);
  expect(mockPagamento.process).toHaveBeenCalledWith(carrinho.total);
});
```

Sinais de alerta:

- Mockar colaboradores internos
- Testar métodos privados
- Asserções sobre contagem/ordem de chamadas
- Teste quebra ao refatorar sem mudança de comportamento
- Nome do teste descreve COMO, não O QUE
- Verificar por meios externos em vez da interface

```typescript
// RUIM: Ignora a interface para verificar
test("criarUsuario salva no banco de dados", async () => {
  await criarUsuario({ nome: "Alice" });
  const linha = await db.query("SELECT * FROM usuarios WHERE nome = ?", ["Alice"]);
  expect(linha).toBeDefined();
});

// BOM: Verifica através da interface
test("criarUsuario torna o usuário recuperável", async () => {
  const usuario = await criarUsuario({ nome: "Alice" });
  const recuperado = await obterUsuario(usuario.id);
  expect(recuperado.nome).toBe("Alice");
});
```

> Nota: Em contextos brasileiros, campos como `nome`, `cpf`, `email` são comuns em entidades. Use os nomes do domínio do projeto.
