# Formato do CONTEXT.md

## Estrutura

```md
# {Nome do Contexto}

{Uma ou duas frases descrevendo o que é este contexto e por que ele existe.}

## Linguagem

**Pedido**:
{Uma ou duas frases descrevendo o termo}
_Evitar_: Compra, transação

**NotaFiscal**:
Uma solicitação de pagamento enviada ao cliente após a entrega.
_Evitar_: Boleto, fatura, cobrança

**Cliente**:
Uma pessoa ou organização que faz pedidos.
_Evitar_: Comprador, conta
```

## Regras

- **Seja opinativo.** Quando múltiplas palavras existem para o mesmo conceito, escolha a melhor e liste as outras em `_Evitar_`.
- **Mantenha definições enxutas.** No máximo uma ou duas frases. Defina o que É, não o que faz.
- **Inclua apenas termos específicos do contexto deste projeto.** Conceitos gerais de programação (timeouts, tipos de erro, padrões utilitários) não pertencem mesmo que o projeto os use extensivamente. Antes de adicionar um termo, pergunte: este é um conceito único deste contexto ou um conceito geral de programação? Apenas o primeiro pertence.
- **Agrupe termos sob subtítulos** quando agrupamentos naturais emergirem. Se todos os termos pertencem a uma única área coesa, uma lista plana é adequada.

## Repositórios de contexto único vs múltiplos

**Contexto único (maioria dos repos):** Um `CONTEXT.md` na raiz do repo.

**Múltiplos contextos:** Um `CONTEXT-MAP.md` na raiz do repo lista os contextos, onde vivem e como se relacionam:

```md
# Mapa de Contextos

## Contextos

- [Pedidos](./src/pedidos/CONTEXT.md) — recebe e acompanha pedidos de clientes
- [Cobranca](./src/cobranca/CONTEXT.md) — gera notas fiscais e processa pagamentos
- [Expedicao](./src/expedicao/CONTEXT.md) — gerencia separação no depósito e envio

## Relacionamentos

- **Pedidos → Expedicao**: Pedidos emite eventos `PedidoRealizado`; Expedicao os consome para iniciar separação
- **Expedicao → Cobranca**: Expedicao emite eventos `EnvioDespachado`; Cobranca os consome para gerar notas fiscais
- **Pedidos ↔ Cobranca**: Tipos compartilhados para `ClienteId` e `Dinheiro`
```

A skill infere qual estrutura se aplica:

- Se `CONTEXT-MAP.md` existe, leia-o para encontrar contextos
- Se apenas um `CONTEXT.md` na raiz existe, contexto único
- Se nenhum existe, crie um `CONTEXT.md` na raiz sob demanda quando o primeiro termo for resolvido

Quando múltiplos contextos existem, infira a qual o tópico atual se relaciona. Se não estiver claro, pergunte.
