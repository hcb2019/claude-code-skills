---
name: setup-pre-commit
description: Configura hooks de pre-commit com Husky, lint-staged (Prettier), verificação de tipos e testes no repositório atual. Use quando o usuário quiser adicionar hooks de pre-commit, configurar Husky, configurar lint-staged ou adicionar formatação/verificação de tipos/testes no momento do commit.
---

# Configurar Hooks de Pre-Commit

## O Que É Configurado

- **Husky** hook de pre-commit
- **lint-staged** executando Prettier em todos os arquivos staged
- **Prettier** config (se ausente)
- Scripts de **typecheck** e **test** no hook de pre-commit

## Passos

### 1. Detectar gerenciador de pacotes

Verifique por `package-lock.json` (npm), `pnpm-lock.yaml` (pnpm), `yarn.lock` (yarn), `bun.lockb` (bun). Use o que estiver presente. Padrão: npm se não estiver claro.

### 2. Instalar dependências

Instale como devDependencies:

```
husky lint-staged prettier
```

### 3. Inicializar Husky

```bash
npx husky init
```

Isso cria o diretório `.husky/` e adiciona `prepare: "husky"` ao package.json.

### 4. Criar `.husky/pre-commit`

Escreva este arquivo (não precisa de shebang para Husky v9+):

```
npx lint-staged
npm run typecheck
npm run test
```

**Adapte**: Substitua `npm` pelo gerenciador de pacotes detectado. Se o repositório não tiver script `typecheck` ou `test` no package.json, omita essas linhas e avise o usuário.

### 5. Criar `.lintstagedrc`

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. Criar `.prettierrc` (se ausente)

Crie apenas se não existir config do Prettier. Use estes padrões:

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. Verificar

- [ ] `.husky/pre-commit` existe e é executável
- [ ] `.lintstagedrc` existe
- [ ] Script `prepare` no package.json é `"husky"`
- [ ] Config do `prettier` existe
- [ ] Execute `npx lint-staged` para verificar se funciona

### 8. Commitar

Adicione todos os arquivos alterados/criados e faça commit com a mensagem: `Add pre-commit hooks (husky + lint-staged + prettier)`

Isso executará os novos hooks de pre-commit — um bom smoke test de que tudo funciona.

## Notas

- Husky v9+ não precisa de shebangs nos arquivos de hook
- `prettier --ignore-unknown` pula arquivos que o Prettier não consegue parsear (imagens, etc.)
- O pre-commit executa lint-staged primeiro (rápido, apenas arquivos staged), depois typecheck e testes completos
