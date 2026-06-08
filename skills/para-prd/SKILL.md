---
name: to-prd
description: Transforma o contexto atual da conversa em um PRD (Documento de Requisitos do Produto) e publica no tracker de issues do projeto. Use quando o usuário quiser criar um PRD a partir do contexto atual.
---

Esta skill pega o contexto atual da conversa e o entendimento do código e produz um PRD. NÃO entreviste o usuário — apenas sintetize o que você já sabe.

O tracker de issues e o vocabulário de labels de triagem devem ter sido fornecidos a você — execute `/setup-matt-pocock-skills` se não.

## Processo

1. Explore o repositório para entender o estado atual do código, se ainda não o fez. Use o vocabulário do glossário de domínio do projeto em todo o PRD e respeite quaisquer ADRs na área afetada.

2. Esboce as costuras nas quais você vai testar a funcionalidade. Prefira costuras existentes a novas. Use a costura mais alta possível. Se novas costuras forem necessárias, proponha-as no ponto mais alto que puder.

Verifique com o usuário se essas costuras correspondem às expectativas dele.

3. Escreva o PRD usando o template abaixo e então publique-o no tracker de issues do projeto (ex: GitHub Issues, Jira, Trello, GitLab). Aplique o label de triagem `ready-for-agent` — sem necessidade de triagem adicional.

<prd-template>

## Declaração do Problema

O problema que o usuário está enfrentando, da perspectiva do usuário.

## Solução

A solução para o problema, da perspectiva do usuário.

## Histórias de Usuário

Uma lista LONGA e numerada de histórias de usuário. Cada história deve estar no formato:

1. Como um <ator>, quero <funcionalidade>, para que <benefício>

<user-story-example>
1. Como cliente de banco digital, quero ver o saldo das minhas contas, para tomar decisões mais informadas sobre meus gastos.
</user-story-example>

Esta lista de histórias de usuário deve ser extremamente abrangente e cobrir todos os aspectos da funcionalidade.

## Decisões de Implementação

Uma lista de decisões de implementação que foram tomadas. Isso pode incluir:

- Os módulos que serão construídos/modificados
- As interfaces desses módulos que serão modificadas
- Esclarecimentos técnicos do desenvolvedor
- Decisões arquiteturais
- Mudanças de schema
- Contratos de API
- Interações específicas

NÃO inclua caminhos de arquivos específicos ou trechos de código. Eles podem ficar desatualizados muito rapidamente.

Exceção: se um protótipo produziu um snippet que codifica uma decisão com mais precisão que prosa (máquina de estados, reducer, schema, formato de tipo), inclua-o inline na decisão relevante e observe brevemente que veio de um protótipo. Recorte apenas as partes ricas em decisão — não uma demo funcional, apenas os trechos importantes.

## Decisões de Teste

Uma lista de decisões de teste que foram tomadas. Inclua:

- Uma descrição do que faz um bom teste (testar apenas comportamento externo, não detalhes de implementação)
- Quais módulos serão testados
- Artefatos anteriores de referência para os testes (ex: tipos similares de testes no código existente)

## Fora do Escopo

Uma descrição das coisas que estão fora do escopo deste PRD.

## Notas Adicionais

Quaisquer notas adicionais sobre a funcionalidade.

</prd-template>
