# Formato de ADR

ADRs vivem em `docs/adr/` e usam numeração sequencial: `0001-slug.md`, `0002-slug.md`, etc.

Crie o diretório `docs/adr/` sob demanda — somente quando a primeira ADR for necessária.

## Template

```md
# {Título curto da decisão}

{1-3 frases: qual o contexto, o que decidimos e por quê.}
```

Só isso. Uma ADR pode ser um único parágrafo. O valor está em registrar *que* uma decisão foi tomada e *por quê* — não em preencher seções.

## Seções opcionais

Inclua apenas quando adicionarem valor genuíno. A maioria das ADRs não vai precisar delas.

- **Status** no frontmatter (`proposed | accepted | deprecated | superseded by ADR-NNNN`) — útil quando decisões são revisitadas
- **Opções Consideradas** — somente quando as alternativas rejeitadas valem a pena lembrar
- **Consequências** — somente quando efeitos colaterais não-óbvios precisam ser destacados

## Numeração

Escaneie `docs/adr/` pelo número mais alto existente e incremente em um.

## Quando oferecer uma ADR

Todas as três condições devem ser verdadeiras:

1. **Difícil de reverter** — o custo de mudar de ideia depois é significativo
2. **Surpreendente sem contexto** — um leitor futuro olhará o código e pensará "por que diabos fizeram assim?"
3. **Resultado de um trade-off real** — havia alternativas genuínas e você escolheu uma por razões específicas

Se uma decisão é fácil de reverter, pule — você simplesmente vai revertê-la. Se não é surpreendente, ninguém vai se perguntar por quê. Se não havia alternativa real, não há nada para registrar além de "fizemos o óbvio."

### O que se qualifica

- **Formato arquitetural.** "Estamos usando um monorepo." "O modelo de escrita é event-sourced, o modelo de leitura é projetado no Postgres."
- **Padrões de integração entre contextos.** "Pedidos e Cobranca se comunicam via eventos de domínio, não HTTP síncrono."
- **Escolhas de tecnologia com lock-in.** Banco de dados, message broker, provedor de auth, destino de deploy. Não qualquer biblioteca — apenas as que levariam um trimestre para trocar.
- **Decisões de fronteira e escopo.** "Dados do cliente pertencem ao contexto Cliente; outros contextos o referenciam apenas por ID." Os "nãos" explícitos são tão valiosos quanto os "sims".
- **Desvios deliberados do caminho óbvio.** "Estamos usando SQL manual em vez de ORM porque X." Qualquer coisa onde um leitor razoável assumiria o oposto. Isso impede o próximo engenheiro de "consertar" algo que foi deliberado.
- **Restrições não visíveis no código.** "Não podemos usar AWS por requisitos de compliance LGPD." "Tempos de resposta devem ser abaixo de 200ms por causa do contrato da API parceira."
- **Alternativas rejeitadas quando a rejeição é não-óbvia.** Se você considerou GraphQL e escolheu REST por razões sutis, registre — senão alguém vai sugerir GraphQL de novo em seis meses.
