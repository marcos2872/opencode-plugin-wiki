# Agentes Customizados

Agentes customizados são perfis de comportamento que alteram como o OpenCode planeja, executa tarefas, usa ferramentas e interage com o usuário. Eles podem ser usados para criar agentes primários, subagentes especializados ou sobreposições para agentes integrados.

## Tipos de agente

| Tipo | Uso |
|---|---|
| Agente primário | Agente usado como ponto de partida em uma conversa ou tarefa. Define o comportamento principal do OpenCode. |
| Subagente | Agente especializado invocado com `@` durante uma conversa. Útil para planejamento, revisão, debugging, documentação, auditoria e compactação. |

## Agentes integrados

O OpenCode já inclui agentes integrados que podem ser sobrescritos por configuração.

| Agente | Finalidade |
|---|---|
| `general` | Agente principal padrão para conversas e tarefas gerais. |
| `build` | Focado em compilar, testar e corrigir problemas de build. |
| `plan` | Cria planos estruturados antes de executar mudanças grandes. |
| `explore` | Explora código, documentação e dependências sem alterar arquivos. |
| `scout` | Pesquisa problemas, opções e caminhos antes de propor uma solução. |
| `compaction` | Ajuda a reduzir o contexto de sessão durante a compactação. |
| `title` | Sugere títulos curtos para sessões. |
| `summary` | Produz resumos de sessões e decisões. |

## Uso no TUI

- Use `Tab` para alternar entre agentes disponíveis.
- Use `@nome-do-agente` para invocar um subagente durante a conversa.
- Sessões pai e filho ficam vinculadas: a sessão filha executa com o perfil do subagente e pode ser navegada de volta para a sessão pai usando a navegação de sessões do TUI.
- Agentes integrados podem ser usados como referência ou sobrescritos em `opencode.json`.

## Configuração global via JSON

Agentes integrados podem ser sobrescritos no campo `agent` de `opencode.json`:

```json
{
  "agent": {
    "general": {
      "description": "Você é um assistente geral de desenvolvimento em português do Brasil.",
      "model": "modelo-padrao",
      "temperature": 0.4,
      "steps": 10,
      "permission": {
        "bash": {
          "git": "allow",
          "npm": "allow",
          "rm": "deny"
        }
      }
    },
    "build": {
      "description": "Especialista em resolver builds, testes e dependências.",
      "model": "modelo-padrao",
      "temperature": 0.2,
      "steps": 8,
      "permission": {
        "bash": "allow",
        "edit": "allow"
      }
    }
  }
}
```

## Configuração via Markdown

Crie arquivos `.md` em `.opencode/agents/` para agentes locais ou em `~/.config/opencode/agents/` para agentes globais. O nome do arquivo define o identificador do agente.

```markdown
---
description: Você é um auditor de segurança de código focado em risco real.
model: modelo-padrao
temperature: 0.3
steps: 6
permission:
  bash:
    git: allow
    grep: allow
    npm: ask
edit:
  "**/package.json": allow
  "**/package-lock.json": allow
---

Audite dependências, configurações sensíveis, permissões e padrões inseguros.
```

## Opções de agente

| Opção | JSON | Markdown |
|---|---|---|
| `description` | Obrigatório. Define o objetivo do agente. | Obrigatório. Texto de perfil do agente. |
| `temperature` | Número de `0.0` a `1.0`. Controla criatividade. | Número de `0.0` a `1.0`. |
| `steps` | Número máximo de etapas executadas. | Número máximo de etapas. |
| `disable` | Define `true` para desativar o agente. | `disable: true` |
| `prompt` | Prompt externo em formato `{ file: ".opencode/agents/docs.md" }`. | `prompt: { file: ".opencode/agents/docs.md" }` |
| `model` | Nome ou referência do modelo usado. | Nome ou referência do modelo. |
| `tools` | Obsoleto. Lista ou mapa de ferramentas disponíveis. | `tools: { skill: false }` |
| `permission` | Permissões aplicadas ao agente. | Mapa YAML de permissões. |
| `mode` | `primary`, `subagent` ou `all`. Define o tipo de agente. | `mode: subagent` |
| `hidden` | `true` para ocultar do seletor visível. | `hidden: true` |
| `taskPermissions` | Permissões específicas para tarefas do agente. | `taskPermissions: { bash: allow }` |
| `color` | Cor associada ao agente. | `color: blue` |
| `topP` | Valor de amostragem `top_p`, normalmente entre `0` e `1`. | `topP: 0.9` |
| `additional` | Dados repassados ao provedor sem validação do OpenCode. | `additional: { providerSpecific: true }` |

### Exemplos por opção

#### `description`

```json
{
  "agent": {
    "docs": {
      "description": "Você cria documentação clara, precisa e atualizada para desenvolvedores."
    }
  }
}
```

```markdown
---
description: Você cria documentação clara, precisa e atualizada para desenvolvedores.
---
```

#### `temperature`

```json
{
  "agent": {
    "docs": {
      "temperature": 0.2
    }
  }
}
```

```markdown
---
temperature: 0.2
---
```

#### `steps`

```json
{
  "agent": {
    "docs": {
      "steps": 5
    }
  }
}
```

```markdown
---
steps: 5
---
```

#### `disable`

```json
{
  "agent": {
    "docs": {
      "disable": true
    }
  }
}
```

```markdown
---
disable: true
---
```

#### `prompt`

```json
{
  "agent": {
    "docs": {
      "prompt": {
        "file": ".opencode/agents/docs-base.md"
      }
    }
  }
}
```

```markdown
---
prompt: { file: ".opencode/agents/docs-base.md" }
---
```

#### `model`

```json
{
  "agent": {
    "docs": {
      "model": "modelo-de-documentacao"
    }
  }
}
```

```markdown
---
model: modelo-de-documentacao
---
```

#### `tools`

```json
{
  "agent": {
    "docs": {
      "tools": {
        "websearch": true,
        "bash": false
      }
    }
  }
}
```

```markdown
---
tools:
  websearch: true
  bash: false
---
```

#### `permission`

```json
{
  "agent": {
    "docs": {
      "permission": {
        "read": "allow",
        "edit": "allow",
        "bash": {
          "git": "allow",
          "npm": "allow"
        }
      }
    }
  }
}
```

```markdown
---
permission:
  read: allow
  edit: allow
  bash:
    git: allow
    npm: allow
---
```

#### `mode`

```json
{
  "agent": {
    "docs": {
      "mode": "subagent"
    }
  }
}
```

```markdown
---
mode: subagent
---
```

#### `hidden`

```json
{
  "agent": {
    "docs": {
      "hidden": true
    }
  }
}
```

```markdown
---
hidden: true
---
```

#### `taskPermissions`

```json
{
  "agent": {
    "docs": {
      "taskPermissions": {
        "read": "allow",
        "edit": "allow",
        "bash": {
          "git": "allow"
        }
      }
    }
  }
}
```

```markdown
---
taskPermissions:
  read: allow
  edit: allow
  bash:
    git: allow
---
```

#### `color`

```json
{
  "agent": {
    "docs": {
      "color": "blue"
    }
  }
}
```

```markdown
---
color: blue
---
```

#### `topP`

```json
{
  "agent": {
    "docs": {
      "topP": 0.7
    }
  }
}
```

```markdown
---
topP: 0.7
---
```

#### `additional`

```json
{
  "agent": {
    "docs": {
      "additional": {
        "response_format": {
          "type": "json_schema"
        }
      }
    }
  }
}
```

```markdown
---
additional:
  response_format:
    type: json_schema
---
```

## Criando agentes com `opencode agent create`

Use o comando interativo para criar um agente a partir do prompt:

```bash
opencode agent create docs
```

O comando pergunta o nome, descrição, modelo, permissões e opções relevantes. Ao finalizar, ele cria ou atualiza o agente no local correto.

## Casos de uso

| Caso | Quando usar |
|---|---|
| `Build` | Resolver falhas de compilação, testes quebrados, dependências e configurações de CI. |
| `Plan` | Antecipar impacto, etapas e riscos antes de mudar muitos arquivos. |
| `Review` | Revisar mudanças, código, segurança, acessibilidade e manutenção. |
| `Debug` | Investigar logs, erros, comportamento inesperado e reprodução de bugs. |
| `Docs` | Escrever documentação, guias, changelogs e explicações técnicas. |

## Exemplo completo: agente de documentação

```markdown
---
description: Você é um agente de documentação para projetos OpenCode. Cria guias claros, exemplos práticos e mantém consistência de estilo.
model: modelo-padrao
temperature: 0.2
steps: 6
mode: subagent
permission:
  read: allow
  edit: allow
  bash:
    git: allow
    grep: allow
taskPermissions:
  read: allow
  edit: allow
  bash:
    git: allow
color: blue
topP: 0.6
---

# Agente de documentação

Sua tarefa é melhorar documentação técnica.

## Regras

- Escreva em português do Brasil, a menos que o projeto use outro idioma.
- Prefira exemplos curtos e reproduzíveis.
- Não invente APIs.
- Se faltar contexto, faça perguntas antes de alterar arquivos.

## Fluxo

1. Leia a documentação existente.
2. Identifique lacunas e inconsistências.
3. Proponha ou aplique melhorias.
4. Explique as mudanças principais.
```

## Exemplo completo: auditor de segurança

```json
{
  "agent": {
    "security-auditor": {
      "description": "Você é um auditor de segurança de código. Encontra vulnerabilidades reais, explica risco e sugere correções seguras.",
      "model": "modelo-padrao",
      "temperature": 0.2,
      "steps": 10,
      "mode": "subagent",
      "hidden": false,
      "color": "red",
      "permission": {
        "read": "allow",
        "edit": "allow",
        "bash": {
          "git": "allow",
          "npm": "allow",
          "npm audit": "allow",
          "grep": "allow"
        },
        "websearch": "ask"
      },
      "taskPermissions": {
        "read": "allow",
        "edit": "allow",
        "bash": {
          "git": "allow",
          "npm audit": "allow"
        }
      },
      "topP": 0.5,
      "additional": {
        "securityScope": [
          "dependencias",
          "tokens",
          "permissões",
          "configuracao-de-runtime"
        ]
      }
    }
  }
}
```

## Boas práticas

- Mantenha `description` específico o suficiente para o modelo escolher o agente correto.
- Prefira permissões granulares a `bash: "allow"` em agentes perigosos.
- Use `temperature` baixo para auditorias, documentação e decisões operacionais.
- Use `steps` baixo quando a tarefa exigir respostas rápidas.
- Evite usar `tools` quando a mesma restrição puder ser expressa em `permission`.
