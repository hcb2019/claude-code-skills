---
name: to-issues
description: Quebra um plano, spec ou PRD em issues independentes no tracker de issues do projeto usando fatias verticais tracer-bullet. Use quando o usuário quiser converter um plano em issues, criar tickets de implementação ou quebrar trabalho em issues.
---

# Para Issues

Quebre um plano em issues que podem ser pegas independentemente usando fatias verticais (tracer bullets).

O tracker de issues e o vocabulário de labels de triagem devem ter sido fornecidos a você — execute `/setup-matt-pocock-skills` se não.

## Processo

### 1. Coletar contexto

Trabalhe a partir do que já está no contexto da conversa. Se o usuário passar uma referência de issue (número, URL ou caminho) como argumento, busque-a do tracker de issues e leia seu corpo completo e comentários.

### 2. Explorar o código (opcional)

Se você ainda não explorou o código, faça-o para entender o estado atual. Títulos e descrições das issues devem usar o vocabulário do glossário de domínio do projeto e respeitar ADRs na área afetada.

### 3. Rascunhar fatias verticais

Quebre o plano em issues de **tracer bullet**. Cada issue é uma fatia vertical fina que corta TODAS as camadas de integração ponta a ponta, NÃO uma fatia horizontal de uma única camada.

As fatias podem ser 'HITL' ou 'AFK'. Fatias HITL exigem interação humana, como uma decisão arquitetural ou revisão de design. Fatias AFK podem ser implementadas e mergeadas sem interação humana. Prefira AFK sobre HITL onde possível.

<vertical-slice-rules>
- Cada fatia entrega um caminho estreito mas COMPLETO através de cada camada (schema, API, UI, testes)
- Uma fatia concluída é demonstrável ou verificável por si só
- Prefira muitas fatias finas a poucas grossas
</vertical-slice-rules>

### 4. Perguntar ao usuário

Apresente a quebra proposta como uma lista numerada. Para cada fatia, mostre:

- **Título**: nome curto e descritivo
- **Tipo**: HITL / AFK
- **Bloqueada por**: quais outras fatias (se houver) devem ser concluídas primeiro
- **Histórias de usuário cobertas**: quais histórias de usuário esta fatia resolve (se o material de origem as tiver)

Pergunte ao usuário:

- A granularidade parece adequada? (muito grossa / muito fina)
- As relações de dependência estão corretas?
- Alguma fatia deve ser mesclada ou dividida ainda mais?
- As fatias corretas estão marcadas como HITL e AFK?

Itere até o usuário aprovar a quebra.

### 5. Publicar as issues no tracker

Para cada fatia aprovada, publique uma nova issue no tracker de issues. Use o template de corpo de issue abaixo. Essas issues são consideradas prontas para agentes AFK, então publique-as com o label de triagem correto a menos que instruído de outra forma.

Publique as issues em ordem de dependência (bloqueadoras primeiro) para poder referenciar identificadores reais no campo "Bloqueada por".

<issue-template>
## Origem

Uma referência para a issue de origem no tracker (se a origem for uma issue existente, caso contrário omita esta seção).

## O que construir

Uma descrição concisa desta fatia vertical. Descreva o comportamento ponta a ponta, não a implementação camada por camada.

Evite caminhos de arquivos ou trechos de código específicos — eles ficam desatualizados rápido. Exceção: se um protótipo produziu um snippet que codifica uma decisão com mais precisão que prosa (máquina de estados, reducer, schema, formato de tipo), inclua-o aqui e observe brevemente que veio de um protótipo. Recorte apenas as partes ricas em decisão.

## Critérios de Aceite

- [ ] Critério 1
- [ ] Critério 2
- [ ] Critério 3

## Bloqueada por

- Uma referência para o ticket bloqueador (se houver)

Ou "Nenhuma — pode começar imediatamente" se não houver bloqueadores.

</issue-template>

NÃO feche ou modifique nenhuma issue de origem.
