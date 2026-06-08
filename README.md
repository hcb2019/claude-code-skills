# 🇧🇷 Pacote de Skills para Claude Code — Desenvolvedor Brasileiro

[![Skills](https://img.shields.io/badge/skills-20-blue)](https://hernandoia.com/produtos/claude-code-skills)
[![Idioma](https://img.shields.io/badge/idioma-PT--BR-green)](https://hernandoia.com)
[![Licença](https://img.shields.io/badge/licença-MIT-purple)](LICENSE)
[![Versão](https://img.shields.io/badge/versão-1.0.0-orange)](https://github.com/hcb2019/claude-code-skills/releases)

**Pare de gerar código lixo. Transforme seu Claude Code em um engenheiro de elite.**

20 skills profissionais em português — debugging sistemático, TDD, arquitetura, code review, produtividade e contexto brasileiro. O primeiro pacote de skills para Claude Code feito para desenvolvedores do Brasil.

---

## 🚀 Instalação (um comando)

```bash
npx @hernandoia/claude-code-skills
```

Ou via curl:
```bash
curl -fsSL https://hernandoia.com/install.sh | bash
```

**Pronto.** 20 skills instaladas. Reinicie o Claude Code e comece a usar.

---

## 📦 O que está incluso

### 🔧 Engenharia de Software (8 skills)
| Skill | Descrição |
|-------|-----------|
| `diagnostico` | Debugging sistemático com 10 métodos de feedback loop |
| `tdd` | Test-driven development: red-green-refactor, mocks, módulos profundos |
| `entrevista-com-docs` | Entrevistas de alinhamento + CONTEXT.md + ADRs |
| `melhorar-arquitetura` | Análise de arquitetura com relatório HTML/Mermaid |
| `para-prd` | Sintetiza PRDs da conversa |
| `para-issues` | Quebra planos em issues verticais (GitHub, Jira, Trello) |
| `triagem` | Máquina de estado de issues: needs-triage → ready → wontfix |
| `visao-geral` | Overview de alto nível de qualquer codebase |

### 🎯 Domínio Técnico (4 skills)
| Skill | Descrição |
|-------|-----------|
| `postgresql-boas-praticas` | Otimização Postgres em 8 categorias |
| `avaliacao-avancada-ia` | Avaliação de LLMs: scoring, pairwise, bias mitigation |
| `contexto-em-arquivos` | Engenharia de contexto via filesystem |
| `prototipo` | Prototipagem descartável: terminal ou UI |

### ⚡ Produtividade (4 skills)
| Skill | Descrição |
|-------|-----------|
| `modo-caverna` | Reduz uso de tokens em ~75% |
| `passar-bastao` | Handoff documents entre agentes |
| `fluxo-gsd` | Sistema de gestão de projetos (baseado em GSD) |
| `criar-skill` | Template + processo para criar suas próprias skills |

### 🇧🇷 Diferencial Brasileiro (2 skills)
| Skill | Descrição |
|-------|-----------|
| `humanizador-pt-br` | 🔥 Remove traços de IA do português (EXCLUSIVO) |
| `comunicacao-interna` | Comunicação corporativa adaptada à cultura BR |

### 🔒 Segurança & Infra (2 skills)
| Skill | Descrição |
|-------|-----------|
| `protetor-git` | Bloqueia comandos git perigosos no Claude Code |
| `setup-pre-commit` | Husky + lint-staged + Prettier |

---

## 🎮 Como usar

Depois de instalar, os comandos ficam disponíveis no Claude Code:

```bash
# Dentro do Claude Code
/diagnostico          # Inicia debugging sistemático
/tdd                  # Ativa modo TDD
/modo-caverna         # Economia de tokens
/humanizador-pt-br    # Remove traços de IA do texto
/entrevista-com-docs  # Prepara documentação do projeto
```

Cada skill é um workflow completo, não um prompt solto. São metodologias de engenharia de software adaptadas para agentes de IA.

---

## 🆚 Por que skills, não prompts?

| Prompts (2023) | Skills (2026) |
|---|---|
| "Você é um especialista em..." | Workflow completo com múltiplos estágios |
| Frase solta | Sistema integrado (diagnóstico → TDD → arquitetura) |
| Funciona 1 vez | Persiste entre sessões do Claude Code |
| Genérico | Contexto brasileiro (PIX, CPF, LGPD, Jira, times BR) |
| Grátis em todo lugar | Curadoria profissional, testado em produção |

---

## 🛠️ Requisitos

- [Claude Code](https://claude.ai/code) instalado
- Git (opcional, para instalação via clone)
- Node.js ≥ 16 (para instalação via npx)

Funciona também com Cursor, Windsurf e OpenCode.

---

## 📖 Documentação

A documentação completa de cada skill está na [página do produto](https://hernandoia.com/produtos/claude-code-skills).

---

## 🤝 Contribuindo

Encontrou um bug? Tem uma sugestão? Abra uma [issue](https://github.com/hcb2019/claude-code-skills/issues) ou envie um PR.

---

## 📄 Licença

MIT © [Hernando](https://hernandoia.com)

---

**Feito com ☕ e 🤖 em São Paulo, Brasil.**
