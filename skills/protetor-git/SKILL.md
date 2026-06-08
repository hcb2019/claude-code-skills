---
name: git-guardrails-claude-code
description: Configura hooks do Claude Code para bloquear comandos git perigosos (push, reset --hard, clean, branch -D, etc.) antes que sejam executados. Use quando o usuário quiser prevenir operações git destrutivas, adicionar hooks de segurança git ou bloquear git push/reset no Claude Code.
---

# Configurar Guardrails do Git

Configura um hook PreToolUse que intercepta e bloqueia comandos git perigosos antes que o Claude os execute.

## O Que É Bloqueado

- `git push` (todas as variantes incluindo `--force`)
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

Quando bloqueado, o Claude vê uma mensagem informando que não tem autorização para acessar esses comandos.

## Passos

### 1. Perguntar o escopo

Pergunte ao usuário: instalar para **apenas este projeto** (`.claude/settings.json`) ou **todos os projetos** (`~/.claude/settings.json`)?

### 2. Copiar o script do hook

O script empacotado está em: [scripts/block-dangerous-git.sh](scripts/block-dangerous-git.sh)

Copie-o para o local de destino baseado no escopo:

- **Projeto**: `.claude/hooks/block-dangerous-git.sh`
- **Global**: `~/.claude/hooks/block-dangerous-git.sh`

Torne-o executável com `chmod +x`.

### 3. Adicionar hook às configurações

Adicione ao arquivo de configurações apropriado:

**Projeto** (`.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

**Global** (`~/.claude/settings.json`):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "~/.claude/hooks/block-dangerous-git.sh"
          }
        ]
      }
    ]
  }
}
```

Se o arquivo de configurações já existir, mescle o hook no array `hooks.PreToolUse` existente — não sobrescreva outras configurações.

### 4. Perguntar sobre customização

Pergunte se o usuário quer adicionar ou remover padrões da lista de bloqueio. Edite o script copiado de acordo.

### 5. Verificar

Execute um teste rápido:

```bash
echo '{"tool_input":{"command":"git push origin main"}}' | <caminho-para-o-script>
```

Deve sair com código 2 e imprimir uma mensagem BLOQUEADO no stderr.
