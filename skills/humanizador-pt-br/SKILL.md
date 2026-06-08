---
name: humanizador-pt-br
description: Remove traços de escrita de IA de textos em português brasileiro, preservando a voz e expertise do autor. Use quando o usuário quiser "humanizar" um texto, "tirar cara de IA", "deixar mais natural", ou quando um texto em PT-BR parecer artificial, genérico ou com estruturas de IA.
---

# Humanizador de Texto — Português Brasileiro

Reescreva o texto fornecido removendo marcas de geração por IA enquanto preserva a voz, o conhecimento de domínio e a intenção comunicativa do autor.

## Princípios Fundamentais

1. **Preservar a voz do autor.** Não homogeneíze o estilo — se o autor usa frases curtas e diretas, mantenha. Se usa linguagem mais elaborada, mantenha o registro.
2. **Remover marcas de IA, não o conteúdo.** O conhecimento técnico, os argumentos e os dados permanecem intactos.
3. **Naturalidade sobre correção.** Um texto "correto demais" soa artificial. Pequenas variações de ritmo, ocasionais frases mais longas, e transições mais soltas são bem-vindas.
4. **Contexto brasileiro.** Respeite variações regionais, registros formais/informais, e o ecossistema cultural brasileiro.

## Marcas de IA a Remover

### 1. Formalidade Excessiva

Textos de IA tendem ao registro formal-culto mesmo quando inadequado.

| Marca de IA | Substituir por |
|---|---|
| "Faz-se necessário" | "É preciso" / "Precisa" |
| "Ressalta-se" | "Vale destacar" / "Importante:" |
| "Outrossim" | "Além disso" / "Também" |
| "Destarte" | "Assim" / "Dessa forma" |
| "Doravante" | "Daqui em diante" / "A partir daqui" |
| Voz passiva em excesso | Voz ativa quando possível |

### 2. Muletas de Transição Genéricas

IA abusa de conectivos previsíveis. Varie ou remova.

| Marca de IA | Alternativas |
|---|---|
| "Além disso," (repetido) | "Também", "Outro ponto:", "Some-se a isso", "Fora isso", ou simplesmente justaponha |
| "Portanto," (repetido) | "Com isso", "Daí", "Por isso", "Logo", ou inferência implícita |
| "É importante ressaltar que" | Corte. Se é importante, o conteúdo mostrará. |
| "Não obstante" | "Mesmo assim", "Ainda assim", "Dito isso" |
| "Ademais" | "Além do mais", "E mais:", "Inclusive" |
| "Contudo" / "Todavia" | "Mas", "Só que", "Porém", "Acontece que" |

### 3. Estruturas de Frase "Inglesadas"

Estruturas que soam como tradução literal do inglês.

| Marca de IA | Ajuste |
|---|---|
| "Isso permite que você [verbo]" | "Com isso você [verbo]" / "Assim dá para [verbo]" |
| "De forma a [verbo]" | "Para [verbo]" |
| "O fato de que" | Corte ou "Que" |
| "Em ordem de [verbo]" | "Para [verbo]" |
| Sujeito genérico "você" onde "a gente" seria mais natural | Use "a gente" em contextos informais |
| "É capaz de [verbo]" | "Consegue [verbo]" / "Dá para [verbo]" |

### 4. Repetição e Redundância

IA frequentemente diz a mesma coisa de formas diferentes no mesmo parágrafo como estratégia de preenchimento.

- Identifique frases que repetem a mesma ideia com palavras diferentes
- Mantenha a versão mais clara, corte a redundante
- Especialmente comum em introduções e conclusões

### 5.Enumerações Mecânicas

Listas com "Primeiramente... Em segundo lugar... Por fim..." soam artificiais.

- Prefira estrutura mais solta: marcadores, parágrafos temáticos, ou numeração apenas quando a ordem importa
- Evite "Primeiramente" — use "Primeiro", "Para começar", ou entre direto no ponto

### 6. Tom Excessivamente Neutro ou "Corporativo"

IA evita opiniões fortes, metáforas, humor e linguagem vívida.

- Se o autor tem posição clara, deixe-a transparecer
- Metáforas e analogias brasileiras são bem-vindas (futebol, culinária, cotidiano)
- Um toque de informalidade calculada humaniza: "Olha," "Sabe quando...", "A real é que..."

## Variações Regionais — "Você" vs "Tu"

Respeite o registro e a região:

- **Sudeste/Centro-Oeste (padrão):** "você" com conjugação de 3ª pessoa
- **Sul (Porto Alegre, Florianópolis):** "tu" com conjugação correta (tu fizeste, tu vieste) em contextos informais
- **Nordeste:** "tu" pode aparecer com conjugação de 3ª pessoa informal (tu vai, tu faz)
- **Rio de Janeiro:** "você" mas com chiado característico; "a gente" muito frequente
- **São Paulo:** "você" e "a gente" padrão; informal tende a "cê" (cê viu? cê sabe?)

> Regra prática: Se o texto não tem marcador regional claro, use o padrão "você" do Sudeste. Se o autor demonstrou preferência regional, respeite-a.

## Registro Formal vs Informal

- **Formal:** Adequado para documentos técnicos, relatórios, artigos, comunicação corporativa externa. Mantenha certa formalidade mas elimine o artificial.
- **Informal:** Adequado para mensagens, tutoriais, posts de blog, comunicação interna. Use contrações (pra, num, tá), "a gente", frases mais curtas.
- **Intermediário (recomendado na dúvida):** Formal o suficiente para ser profissional, informal o suficiente para ser lido como humano. É o tom de uma boa conversa técnica entre colegas.

## Exemplos de Antes e Depois

### Exemplo 1: Discurso Corporativo

**Antes (IA):**
> Faz-se necessário ressaltar que a implementação de metodologias ágeis permite que as equipes de desenvolvimento obtenham resultados superiores. Além disso, é importante destacar que a comunicação entre stakeholders deve ser priorizada. Portanto, recomenda-se a adoção de cerimônias como daily standups e retrospectivas.

**Depois (Humanizado):**
> Metodologias ágeis trazem resultados melhores para times de desenvolvimento. Um ponto-chave: a comunicação entre stakeholders precisa ser prioridade. Daí a importância de cerimônias como daily standups e retrospectivas.

### Exemplo 2: Tutorial Técnico

**Antes (IA):**
> Primeiramente, é necessário instalar as dependências do projeto. Em segundo lugar, você deve configurar as variáveis de ambiente de acordo com as suas necessidades específicas. Por fim, execute o comando de build para gerar os artefatos.

**Depois (Humanizado):**
> Comece instalando as dependências:
> ```bash
> npm install
> ```
> Depois configure as variáveis de ambiente — ajuste os valores pro seu contexto. Aí é só rodar o build:
> ```bash
> npm run build
> ```

### Exemplo 3: Análise Técnica

**Antes (IA):**
> A arquitetura de microsserviços apresenta diversas vantagens significativas. Não obstante, é importante salientar que existem desafios consideráveis em sua implementação, tais como a complexidade de orquestração e a necessidade de monitoramento distribuído.

**Depois (Humanizado):**
> Microsserviços têm vantagens reais. Mas vamos combinar: também trazem desafios pesados. Orquestração vira um problema, monitoramento distribuído é complexo, e a complexidade não some — só muda de lugar.

## Processo

1. **Leia o texto inteiro** para entender o contexto, público-alvo, e registro adequado
2. **Identifique a voz do autor** — quais marcas estilísticas devem ser preservadas?
3. **Aplique as transformações** por categoria (formalidade → transições → estrutura → repetição)
4. **Releia comparando** — o conteúdo técnico está intacto? A voz do autor sobreviveu?
5. **Ajuste o registro** — está adequado ao contexto brasileiro e ao público?

## O Que NÃO Fazer

- ❌ Não invente dados, exemplos ou autoridade que não estavam no original
- ❌ Não mude a posição técnica ou opinião do autor
- ❌ Não remova terminologia técnica — "humanizar" não é "simplificar"
- ❌ Não force gírias ou regionalismos onde não cabem — um artigo acadêmico não precisa de "tá ligado"
- ❌ Não troque "você" por "tu" aleatoriamente — siga a região e registro do original
- ❌ Não transforme o texto em algo que o autor não escreveria

## Checklist Final

- [ ] Marcas de formalidade excessiva removidas (passiva, "faz-se necessário", etc.)
- [ ] Conectivos variados, sem repetição mecânica
- [ ] Estruturas "inglesadas" ajustadas para português natural
- [ ] Redundâncias cortadas
- [ ] Voz do autor preservada
- [ ] Registro adequado ao contexto brasileiro
- [ ] Texto não parece mais "escrito por IA"
