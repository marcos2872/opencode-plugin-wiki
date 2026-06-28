# Skills de agentes OpenCode

Skills são instruções reutilizáveis armazenadas como `SKILL.md` em diretórios específicos. O OpenCode descobre essas skills e um agente pode carregá-las sob demanda por meio da ferramenta `skill`.

## Estrutura de arquivos

Crie uma pasta por skill e coloque um arquivo `SKILL.md` dentro dela:

```text
<projeto>/.opencode/skills/git-release/SKILL.md
```

## Locais de descoberta

O OpenCode procura skills em:

- `.opencode/skills/<name>/SKILL.md`
- `~/.config/opencode/skills/<name>/SKILL.md`
- `.claude/skills/<name>/SKILL.md`
- `~/.claude/skills/<name>/SKILL.md`
- `.agents/skills/<name>/SKILL.md`
- `~/.agents/skills/<name>/SKILL.md`

Para projetos locais, o OpenCode percorre o diretório atual até o worktree Git.

## Frontmatter obrigatório

Cada `SKILL.md` começa com YAML frontmatter. Campos reconhecidos:

- `name` — obrigatório.
- `description` — obrigatório.
- `license` — opcional.
- `compatibility` — opcional.
- `metadata` — opcional, mapa de strings.

Exemplo:

```markdown
---
name: git-release
description: Create consistent releases and changelogs
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---

## O que eu faço
- Draft release notes a partir de PRs.
- Proponha versionamento.
- Forneça comando `gh release create`.

## Quando usar
Use quando estiver preparando uma versão tagada.
```

## Regras de nome

`name` deve:

- Ter 1 a 64 caracteres.
- Ser minúsculo, alfanumérico e com hífens únicos.
- Não começar ou terminar com `-`.
- Não conter `--`.
- Ser igual ao nome da pasta que contém `SKILL.md`.

Regex:

```text
^[a-z0-9]+(-[a-z0-9]+)*$
```

## Exemplo completo

```markdown
---
name: project-setup
description: Configure the project scaffold and initialize development workflow
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: setup
---

## O que eu faço
- Inicialize estrutura básica do projeto.
- Verifique dependências principais.
- Sugira comandos de desenvolvimento.

## Quando usar
Use no início de projetos novos ou quando a estrutura estiver incompleta.
```

## Permissões

Permissões controlam quais skills podem ser carregadas.

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "pr-review": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| Valor | Comportamento |
|---|---|
| `allow` | Skill carrega imediatamente. |
| `deny` | Skill fica oculta e acesso é rejeitado. |
| `ask` | Usuário é perguntado antes de carregar. |

Padrões aceitam curingas como `internal-*`.

## Override por agente

Para agentes customizados, use frontmatter no agente:

```yaml
---
permission:
  skill:
    "documents-*": "allow"
---
```

Para agentes internos, use `opencode.json`:

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": {
          "internal-*": "allow"
        }
      }
    }
  }
}
```

## Desabilitar ferramenta `skill`

Para agentes customizados:

```yaml
---
tools:
  skill: false
---
```

Para agentes internos:

```json
{
  "agent": {
    "plan": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

Quando desabilitada, a seção de skills disponíveis é omitida.

## Como o agente acessa skills

O agente recebe uma lista de skills disponíveis e chama:

```text
skill({ name: "git-release" })
```

## Troubleshooting

Se uma skill não aparece:

1. Verifique se o arquivo se chama exatamente `SKILL.md`.
2. Confira se `name` e `description` existem no frontmatter.
3. Certifique-se de que o nome da skill é único em todos os locais.
4. Verifique permissões; `deny` oculta a skill.
5. Confirme se o diretório está dentro de `.opencode`, `.claude` ou `.agents`.
6. Reinicie a sessão para recarregar a descoberta.

## Boas práticas

- Mantenha cada skill curta e com propósito único.
- Use `description` específico o suficiente para o agente escolher corretamente.
- Evite instruções conflitantes em skills globais.
- Use `metadata` para contexto operacional.
- Prefira skills locais para projetos com fluxo específico.
