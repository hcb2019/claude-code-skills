# Linguagem

Vocabulário compartilhado para toda sugestão que esta skill faz. Use estes termos exatamente — não substitua por "componente", "serviço", "API" ou "fronteira". Linguagem consistente é o ponto central.

## Termos

**Módulo**
Qualquer coisa com uma interface e uma implementação. Deliberadamente agnóstico de escala — aplica-se igualmente a uma função, classe, pacote ou slice que cruza camadas.
_Evitar_: unidade, componente, serviço.

**Interface**
Tudo que um chamador precisa saber para usar o módulo corretamente. Inclui a assinatura de tipo, mas também invariantes, restrições de ordenação, modos de erro, configuração necessária e características de performance.
_Evitar_: API, assinatura (muito estreito — referem-se apenas à superfície de tipo).

**Implementação**
O que está dentro de um módulo — seu corpo de código. Distinto de **Adaptador**: uma coisa pode ser um adaptador pequeno com uma implementação grande (um repo Postgres) ou um adaptador grande com uma implementação pequena (um fake em memória). Use "adaptador" quando a costura é o tópico; "implementação" caso contrário.

**Profundidade**
Alavancagem na interface — a quantidade de comportamento que um chamador (ou teste) pode exercitar por unidade de interface que precisa aprender. Um módulo é **profundo** quando uma grande quantidade de comportamento está atrás de uma interface pequena. Um módulo é **raso** quando a interface é quase tão complexa quanto a implementação.

**Costura** _(do Michael Feathers)_
Um lugar onde você pode alterar comportamento sem editar naquele lugar. A *localização* na qual a interface de um módulo vive. Escolher onde colocar a costura é sua própria decisão de design, distinta do que vai atrás dela.
_Evitar_: fronteira (sobrecarregado com bounded context do DDD).

**Adaptador**
Uma coisa concreta que satisfaz uma interface em uma costura. Descreve *papel* (qual slot preenche), não substância (o que está dentro).

**Alavancagem**
O que os chamadores ganham com profundidade. Mais capacidade por unidade de interface que precisam aprender. Uma implementação compensa em N pontos de chamada e M testes.

**Localidade**
O que mantenedores ganham com profundidade. Mudança, bugs, conhecimento e verificação concentram-se em um lugar em vez de se espalhar pelos chamadores. Conserta uma vez, consertado em todos os lugares.

## Princípios

- **Profundidade é uma propriedade da interface, não da implementação.** Um módulo profundo pode ser composto internamente de partes pequenas, mockáveis e trocáveis — elas simplesmente não fazem parte da interface. Um módulo pode ter **costuras internas** (privadas à sua implementação, usadas por seus próprios testes) bem como a **costura externa** em sua interface.
- **O teste de deleção.** Imagine deletar o módulo. Se a complexidade desaparece, o módulo não estava escondendo nada (era um repassador). Se a complexidade reaparece em N chamadores, o módulo estava se pagando.
- **A interface é a superfície de teste.** Chamadores e testes cruzam a mesma costura. Se você quer testar *além* da interface, o módulo provavelmente tem o formato errado.
- **Um adaptador significa uma costura hipotética. Dois adaptadores significam uma costura real.** Não introduza uma costura a menos que algo realmente varie através dela.

## Relacionamentos

- Um **Módulo** tem exatamente uma **Interface** (a superfície que apresenta a chamadores e testes).
- **Profundidade** é uma propriedade de um **Módulo**, medida contra sua **Interface**.
- Uma **Costura** é onde a **Interface** de um **Módulo** vive.
- Um **Adaptador** fica em uma **Costura** e satisfaz a **Interface**.
- **Profundidade** produz **Alavancagem** para chamadores e **Localidade** para mantenedores.

## Enquadramentos rejeitados

- **Profundidade como razão de linhas-de-implementação para linhas-de-interface** (Ousterhout): recompensa inchar a implementação. Usamos profundidade-como-alavancagem.
- **"Interface" como a keyword `interface` do TypeScript ou métodos públicos de uma classe**: muito estreito — interface aqui inclui todo fato que um chamador precisa saber.
- **"Fronteira"**: sobrecarregado com bounded context do DDD. Diga **costura** ou **interface**.
