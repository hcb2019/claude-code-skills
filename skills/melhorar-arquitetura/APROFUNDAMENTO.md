# Aprofundamento

Como aprofundar um agrupamento de módulos rasos com segurança, dadas suas dependências. Assume o vocabulário em [LINGUAGEM.md](LINGUAGEM.md) — **módulo**, **interface**, **costura**, **adaptador**.

## Categorias de dependência

Ao avaliar um candidato para aprofundamento, classifique suas dependências. A categoria determina como o módulo aprofundado é testado através de sua costura.

### 1. Em processo (in-process)

Computação pura, estado em memória, sem I/O. Sempre aprofundável — mescle os módulos e teste através da nova interface diretamente. Nenhum adaptador necessário.

### 2. Substituível localmente (local-substitutable)

Dependências que têm substitutos de teste locais (PGLite para Postgres, sistema de arquivos em memória). Aprofundável se o substituto existir. O módulo aprofundado é testado com o substituto rodando na suite de testes. A costura é interna; nenhum port na interface externa do módulo.

### 3. Remoto mas próprio (Ports & Adapters)

Seus próprios serviços através de uma fronteira de rede (microsserviços, APIs internas). Defina um **port** (interface) na costura. O módulo profundo detém a lógica; o transporte é injetado como um **adaptador**. Testes usam um adaptador em memória. Produção usa um adaptador HTTP/gRPC/fila.

Formato da recomendação: *"Defina um port na costura, implemente um adaptador HTTP para produção e um adaptador em memória para testes, para que a lógica fique em um módulo profundo mesmo sendo implantada através de rede."*

### 4. Verdadeiramente externo (Mock)

Serviços de terceiros (Stripe, Twilio, Mercado Pago, etc.) que você não controla. O módulo aprofundado recebe a dependência externa como um port injetado; testes fornecem um adaptador mock.

## Disciplina de costura

- **Um adaptador significa costura hipotética. Dois adaptadores significam costura real.** Não introduza um port a menos que pelo menos dois adaptadores sejam justificados (tipicamente produção + teste). Uma costura de adaptador único é apenas indireção.
- **Costuras internas vs costuras externas.** Um módulo profundo pode ter costuras internas (privadas à sua implementação, usadas por seus próprios testes) bem como a costura externa em sua interface. Não exponha costuras internas através da interface só porque os testes as usam.

## Estratégia de teste: substitua, não sobreponha

- Testes unitários antigos em módulos rasos viram lixo quando testes na interface do módulo aprofundado existem — delete-os.
- Escreva novos testes na interface do módulo aprofundado. A **interface é a superfície de teste**.
- Testes devem asserir sobre resultados observáveis através da interface, não estado interno.
- Testes devem sobreviver a refatorações internas — descrevem comportamento, não implementação. Se um teste precisa mudar quando a implementação muda, está testando além da interface.
