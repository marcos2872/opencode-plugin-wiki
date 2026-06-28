# Permissões

Permissões controlam quais ações o OpenCode e os agentes podem executar. Elas protegem arquivos, shell, ferramentas externas, conteúdo da web e operações de alto risco.

## Ações

| Ação | Comportamento |
|---|---|
| `allow` | Executa a ação sem perguntar. |
| `ask` | Pede confirmação antes de executar. |
| `deny` | Bloqueia a ação. |

## Configuração global

Use o campo `permission` em `opencode.json` para definir permissões padrão:

```json
{
  "permission": {
    "*": "ask",
    "bash": "allow",
    "edit": "allow",
    "read": "allow"
  }
}
```

Exemplo restritivo:

```json
{
  "permission": {
    "*": "ask",
    "bash": {
      "git": "allow",
      "npm": "ask",
      "rm": "deny",
      "grep *": "allow"
    },
    "edit": {
      "**/*.md": "allow",
      "**/package.json": "allow",
      ".env*": "deny"
    }
  }
}
```

## Regras granulares

As permissões podem receber um objeto com padrões. Para `bash`, os padrões normalmente correspondem ao comando. Para `edit`, os padrões normalmente correspondem a caminhos de arquivos.

```json
{
  "permission": {
    "bash": {
      "git": "allow",
      "npm": "ask",
      "rm": "deny",
      "grep *": "allow"
    },
    "edit": {
      "**/*.ts": "allow",
      "**/*.tsx": "allow",
      "**/package.json": "allow",
      ".env*": "deny"
    }
  }
}
```

## Coringas

| Padrão | Significado |
|---|---|
| `*` | Qualquer sequência de caracteres. |
| `?` | Um único caractere. |
| `{a,b}` | Alternância entre padrões, quando suportada pelo provedor. |
| `**` | Qualquer caminho, inclusive subdiretórios. |

Exemplos:

```text
git
npm
npm test
grep *
rm
rm **
**/*.ts
**/package*.json
.env*
```

## Expansão de home

Padrões podem expandir diretório home:

```json
{
  "permission": {
    "bash": {
      "~/.ssh/*": "deny",
      "$HOME/.aws/*": "deny"
    },
    "edit": {
      "~/Secrets/*": "deny"
    }
  }
}
```

Use `~` ou `$HOME/` quando quiser proteger arquivos fora do worktree.

## Diretórios externos

`external_directory` permite acesso a caminhos fora do worktree. Por padrão, esse acesso deve ser perguntado.

```json
{
  "permission": {
    "external_directory": {
      "~/Downloads/*": "ask",
      "~/Documents/*": "deny"
    }
  }
}
```

Use essa permissão quando uma ferramenta precisar ler ou escrever arquivos em locais que não pertencem ao projeto atual.

## Permissões disponíveis

| Permissão | Descrição |
|---|---|
| `read` | Leitura de arquivos locais. |
| `edit` | Cobre `write`, `edit` e `patch`. Permite criação, substituição, sobrescrita e aplicação de patches. |
| `glob` | Busca arquivos por padrões de nome. |
| `grep` | Busca texto com expressão regular em conteúdo. |
| `bash` | Executa comandos em shell. |
| `task` | Executa tarefas auxiliares ou fluxos internos. |
| `skill` | Carrega `SKILL.md` ou skills associadas. |
| `lsp` | Usa ferramentas LSP como `goToDefinition`, `findReferences` e `hover`. |
| `webfetch` | Busca conteúdo da web. |
| `websearch` | Pesquisa na web. |
| `external_directory` | Permite acesso a diretórios externos ao worktree. |
| `doom_loop` | Permite loops de execução de alta intensidade. |

## Padrões aceitos

A maioria das permissões padrão é `allow`. Alguns comportamentos especiais:

- Arquivos `.env` e arquivos semelhantes são negados por padrão.
- `external_directory` usa `ask` por padrão.
- `doom_loop` usa `ask` por padrão.
- Ferramentas sensíveis podem ser bloqueadas por regra específica mesmo quando a categoria geral está como `allow`.

## Interface de `ask`

Quando uma permissão está como `ask`, a interface pode oferecer estas respostas:

| Resposta | Uso |
|---|---|
| `once` | Autoriza a ação atual e registra a decisão no contexto necessário. |
| `always` | Permite a ação agora e salva a preferência para solicitações futuras semelhantes. |
| `reject` | Rejeita a ação atual. |

Use `deny` em `opencode.json` quando a intenção for bloquear permanentemente um comando, caminho ou ferramenta.

## Substituir permissões por agente

Agentes podem sobrescrever permissões globais com o campo `permission` do agente.

```json
{
  "agent": {
    "review": {
      "permission": {
        "read": "allow",
        "edit": "allow",
        "bash": {
          "git": "allow",
          "npm": "ask",
          "rm": "deny",
          "grep *": "allow"
        },
        "edit": {
          "**/*.ts": "allow",
          "**/*.tsx": "allow",
          "**/package.json": "deny"
        }
      }
    }
  }
}
```

Em Markdown:

```markdown
---
permission:
  read: allow
  edit: allow
  bash:
    git: allow
    npm: ask
    rm: deny
    grep *: allow
  edit:
    "**/*.ts": allow
    "**/*.tsx": allow
    "**/package.json": deny
---
```

## Exemplos com `bash`

### Permitir `git`

```json
{
  "permission": {
    "bash": {
      "git": "allow"
    }
  }
}
```

```markdown
---
permission:
  bash:
    git: allow
---
```

### Permitir `npm`

```json
{
  "permission": {
    "bash": {
      "npm": "allow",
      "npm audit": "allow"
    }
  }
}
```

```markdown
---
permission:
  bash:
    npm: allow
    npm audit: allow
---
```

### Negar `rm`

```json
{
  "permission": {
    "bash": {
      "rm": "deny",
      "rm **": "deny"
    }
  }
}
```

```markdown
---
permission:
  bash:
    rm: deny
    rm **: deny
---
```

### Permitir `grep`

```json
{
  "permission": {
    "bash": {
      "grep *": "allow"
    }
  }
}
```

```markdown
---
permission:
  bash:
    grep *: allow
---
```

## Boas práticas

- Prefira permissões específicas a `*` quando o objetivo for segurança.
- Use `ask` para comandos perigosos e `allow` apenas para rotinas conhecidas.
- Mantenha `.env`, segredos e arquivos de autenticação negados por padrão.
- Reavalie permissões após adicionar comandos customizados ou servidores MCP.
- Agentes com acesso amplo devem ter `steps` e `temperature` moderados.
