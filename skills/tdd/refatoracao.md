# Candidatos a Refatoração

Após ciclo de TDD, procure por:

- **Duplicação** → Extrair função/classe
- **Métodos longos** → Quebrar em helpers privados (mantenha testes na interface pública)
- **Módulos rasos** → Combinar ou aprofundar
- **Inveja de funcionalidade** → Mover lógica para onde os dados vivem
- **Obsessão por primitivos** → Introduzir value objects (ex: `CPF`, `CNPJ`, `Email`, `Telefone`)
- **Código existente** que o novo código revela como problemático
