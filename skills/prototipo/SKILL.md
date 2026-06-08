---
name: prototype
description: Constrói um protótipo descartável para explorar um design antes de se comprometer com ele. Rotas entre dois ramos — um app de terminal interativo para questões de estado/lógica de negócio, ou várias variações de UI radicalmente diferentes alternáveis a partir de uma rota. Use quando o usuário quiser prototipar, validar um modelo de dados ou máquina de estados, esboçar uma UI, explorar opções de design, ou disser "prototipa isso", "me deixa brincar com isso", "tenta alguns designs".
---

# Protótipo

Um protótipo é **código descartável que responde uma pergunta**. A pergunta decide o formato.

## Escolha um ramo

Identifique qual pergunta está sendo respondida — a partir do prompt do usuário, do código ao redor, ou perguntando se o usuário estiver disponível:

- **"Essa lógica / modelo de estado parece certo?"** → [LOGICA.md](LOGICA.md). Construa um mini app de terminal interativo que empurre a máquina de estados por casos difíceis de raciocinar no papel.
- **"Como isso deveria parecer?"** → [UI.md](UI.md). Gere várias variações de UI radicalmente diferentes em uma única rota, alternáveis via parâmetro de URL e uma barra flutuante inferior.

Os dois ramos produzem artefatos muito diferentes — errar isso desperdiça o protótipo inteiro. Se a pergunta for genuinamente ambígua e o usuário não estiver acessível, escolha por padrão o ramo que melhor combina com o código ao redor (um módulo backend → lógica; uma página ou componente → UI) e declare a suposição no topo do protótipo.

## Regras que se aplicam a ambos

1. **Descartável desde o primeiro dia, e claramente marcado como tal.** Posicione o código do protótipo perto de onde ele será realmente usado (ao lado do módulo ou página para o qual está prototipando) para que o contexto seja óbvio — mas nomeie-o de forma que um leitor casual veja que é um protótipo, não produção. Para rotas de UI descartáveis, obedeça qualquer convenção de roteamento que o projeto já use; não invente uma nova estrutura de nível superior.
2. **Um comando para executar.** O que quer que o task runner existente do projeto suporte — `pnpm <nome>`, `python <caminho>`, `bun <caminho>`, etc. O usuário deve poder iniciar sem pensar.
3. **Sem persistência por padrão.** Estado vive em memória. Persistência é a coisa que o protótipo está *verificando*, não algo do qual deveria depender. Se a pergunta envolver explicitamente banco de dados, use um DB scratch ou um arquivo local com um nome claro de "PROTÓTIPO — me apague".
4. **Pule o polimento.** Sem testes, sem tratamento de erros além do que torna o protótipo *executável*, sem abstrações. O ponto é aprender algo rápido e depois deletar.
5. **Exponha o estado.** Após cada ação (lógica) ou em cada troca de variante (UI), imprima ou renderize o estado completo relevante para que o usuário possa ver o que mudou.
6. **Delete ou absorva quando terminar.** Quando o protótipo tiver respondido sua pergunta, ou delete-o ou incorpore a decisão validada no código real — não o deixe apodrecendo no repositório.

## Quando terminar

A *resposta* é a única coisa que vale a pena guardar de um protótipo. Capture-a em algum lugar durável (mensagem de commit, ADR, issue, ou um `NOTAS.md` ao lado do protótipo) junto com a pergunta que ele estava respondendo. Se o usuário estiver por perto, essa captura é uma conversa rápida; se não, deixe o placeholder para que eles (ou você, na próxima passada) possam preencher o veredito antes de deletar o protótipo.
