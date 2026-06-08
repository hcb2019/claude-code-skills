# Base de Conhecimento Fora do Escopo

O diretório `.out-of-scope/` em um repositório armazena registros persistentes de solicitações de funcionalidade rejeitadas. Serve a dois propósitos:

1. **Memória institucional** — por que uma funcionalidade foi rejeitada, para que o raciocínio não seja perdido quando a issue é fechada
2. **Deduplicação** — quando uma nova issue chega que corresponde a uma rejeição anterior, a skill pode expor a decisão anterior em vez de re-litigar

## Estrutura do diretório

```
.out-of-scope/
├── modo-escuro.md
├── sistema-de-plugins.md
└── api-graphql.md
```

Um arquivo por **conceito**, não por issue. Múltiplas issues solicitando a mesma coisa são agrupadas em um arquivo.

## Formato do arquivo

O arquivo deve ser escrito em um estilo relaxado e legível — mais como um pequeno documento de design do que uma entrada de banco de dados. Use parágrafos, exemplos de código e exemplos para tornar o raciocínio claro e útil para alguém o encontrando pela primeira vez.

```markdown
# Modo Escuro

Este projeto não suporta modo escuro ou tematização para o usuário.

## Por que está fora do escopo

O pipeline de renderização assume uma única paleta de cores definida em
`ThemeConfig`. Suportar múltiplos temas exigiria:

- Um context provider de tema envolvendo toda a árvore de componentes
- Resolução de estilo consciente de tema por componente
- Uma camada de persistência para preferências de tema do usuário

Esta é uma mudança arquitetural significativa que não se alinha com o
foco do projeto em autoria de conteúdo. Tematização é uma preocupação
para consumidores downstream que incorporam ou redistribuem a saída.

```ts
// A interface ThemeConfig atual não foi projetada para troca em runtime:
interface ThemeConfig {
  colors: ColorPalette; // paleta única, resolvida em tempo de build
  fonts: FontStack;
}
```

## Solicitações anteriores

- #42 — "Adicionar suporte a modo escuro"
- #87 — "Tema noturno para acessibilidade"
- #134 — "Opção de tema escuro"
```

### Nomeando o arquivo

Use um nome curto e descritivo em kebab-case para o conceito: `modo-escuro.md`, `sistema-de-plugins.md`, `api-graphql.md`. O nome deve ser reconhecível o suficiente para que alguém navegando no diretório entenda o que foi rejeitado sem abrir o arquivo.

### Escrevendo a razão

A razão deve ser substantiva — não "não queremos isso" mas por quê. Boas razões referenciam:

- Escopo ou filosofia do projeto ("Este projeto foca em X; tematização é uma preocupação downstream")
- Restrições técnicas ("Suportar isso exigiria Y, o que conflita com nossa arquitetura Z")
- Decisões estratégicas ("Escolhemos usar A em vez de B porque...")

A razão deve ser durável. Evite referenciar circunstâncias temporárias ("estamos muito ocupados agora") — essas não são rejeições reais, são adiamentos.

## Quando verificar `.out-of-scope/`

Durante a triagem (Passo 1: Coletar contexto), leia todos os arquivos em `.out-of-scope/`. Ao avaliar uma nova issue:

- Verifique se a solicitação corresponde a um conceito existente fora do escopo
- A correspondência é por similaridade de conceito, não palavra-chave — "tema noturno" corresponde a `modo-escuro.md`
- Se houver correspondência, exponha ao mantenedor: "Isso é similar a `.out-of-scope/modo-escuro.md` — rejeitamos isso antes porque [razão]. Você ainda pensa da mesma forma?"

O mantenedor pode:

- **Confirmar** — a nova issue é adicionada à lista "Solicitações anteriores" do arquivo existente, então fechada
- **Reconsiderar** — o arquivo fora do escopo é deletado ou atualizado, e a issue prossegue pela triagem normal
- **Discordar** — as issues são relacionadas mas distintas, prosseguir com triagem normal

## Quando escrever em `.out-of-scope/`

Apenas quando um **enhancement** (não um bug) é rejeitado como `wontfix`. O fluxo:

1. Mantenedor decide que uma solicitação de funcionalidade está fora do escopo
2. Verifique se já existe um arquivo `.out-of-scope/` correspondente
3. Se sim: anexe a nova issue à lista "Solicitações anteriores"
4. Se não: crie um novo arquivo com o nome do conceito, decisão, razão e primeira solicitação anterior
5. Poste um comentário na issue explicando a decisão e mencionando o arquivo `.out-of-scope/`
6. Feche a issue com o label `wontfix`

## Atualizando ou removendo arquivos fora do escopo

Se o mantenedor mudar de ideia sobre um conceito previamente rejeitado:

- Delete o arquivo `.out-of-scope/`
- A skill não precisa reabrir issues antigas — são registros históricos
- A nova issue que disparou a reconsideração prossegue pela triagem normal
