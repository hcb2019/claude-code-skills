---
name: write-a-skill
description: Crie novas skills de agente com estrutura adequada, disclosure progressivo e recursos empacotados. Use quando o usuário quiser criar, escrever ou construir uma nova skill.
---

# Escrevendo Skills

## Processo

1. **Levantar requisitos** - pergunte ao usuário sobre:
   - Qual tarefa/domínio a skill cobre?
   - Quais casos de uso específicos ela deve tratar?
   - Precisa de scripts executáveis ou apenas instruções?
   - Algum material de referência para incluir?

2. **Criar rascunho da skill** - crie:
   - SKILL.md com instruções concisas
   - Arquivos de referência adicionais se o conteúdo exceder 500 linhas
   - Scripts utilitários se operações determinísticas forem necessárias

3. **Revisar com o usuário** - apresente o rascunho e pergunte:
   - Isso cobre seus casos de uso?
   - Algo faltando ou confuso?
   - Alguma seção deveria ter mais/menos detalhes?

## Estrutura da Skill

```
nome-da-skill/
├── SKILL.md           # Instruções principais (obrigatório)
├── REFERENCIA.md      # Documentação detalhada (se necessário)
├── EXEMPLOS.md        # Exemplos de uso (se necessário)
└── scripts/           # Scripts utilitários (se necessário)
    └── auxiliar.js
```

## Template do SKILL.md

```md
---
name: nome-da-skill
description: Descrição breve da capacidade. Use quando [gatilhos específicos].
---

# Nome da Skill

## Início rápido

[Exemplo mínimo funcional]

## Fluxos de trabalho

[Processos passo a passo com checklists para tarefas complexas]

## Funcionalidades avançadas

[Link para arquivos separados: Veja [REFERENCIA.md](REFERENCIA.md)]
```

## Requisitos da Descrição

A descrição é **a única coisa que seu agente vê** ao decidir qual skill carregar. Ela aparece no system prompt junto com todas as outras skills instaladas. Seu agente lê essas descrições e escolhe a skill relevante baseado na solicitação do usuário.

**Objetivo**: Dar ao agente informação suficiente para saber:

1. Qual capacidade esta skill fornece
2. Quando/por que acioná-la (palavras-chave específicas, contextos, tipos de arquivo)

**Formato**:

- Máximo 1024 caracteres
- Escreva em terceira pessoa
- Primeira frase: o que faz
- Segunda frase: "Use quando [gatilhos específicos]"

**Bom exemplo**:

```
Extrai texto e tabelas de arquivos PDF, preenche formulários, mescla documentos. Use quando trabalhar com arquivos PDF ou quando o usuário mencionar PDFs, formulários ou extração de documentos.
```

**Exemplo ruim**:

```
Ajuda com documentos.
```

O exemplo ruim não dá ao agente nenhuma forma de distinguir esta skill de outras skills de documento.

## Quando Adicionar Scripts

Adicione scripts utilitários quando:

- A operação é determinística (validação, formatação)
- O mesmo código seria gerado repetidamente
- Erros precisam de tratamento explícito

Scripts economizam tokens e melhoram a confiabilidade comparado ao código gerado.

## Quando Dividir Arquivos

Divida em arquivos separados quando:

- SKILL.md exceder 100 linhas
- O conteúdo tem domínios distintos (ex: schemas de finanças vs vendas)
- Funcionalidades avançadas raramente são necessárias

## Checklist de Revisão

Após o rascunho, verifique:

- [ ] Descrição inclui gatilhos ("Use quando...")
- [ ] SKILL.md com menos de 100 linhas
- [ ] Sem informações sensíveis ao tempo
- [ ] Terminologia consistente
- [ ] Exemplos concretos incluídos
- [ ] Referências com um nível de profundidade
