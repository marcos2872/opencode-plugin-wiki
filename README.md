# 🧩 OpenCode Plugin Wiki

Wiki completa em português sobre criação de plugins para o [OpenCode](https://opencode.ai).

## Sobre

Este repositório documenta todas as capacidades de plugins do OpenCode — hooks, eventos, custom tools, agentes, permissões, SDK e muito mais. Cada tópico tem seu próprio arquivo de referência em `refs/` para consulta rápida.

## Índice

### Fundamentos

| Tópico | Descrição |
|--------|-----------|
| [Estrutura Básica](refs/estrutura-basica.md) | Anatomia de um plugin: função, contexto (`project`, `client`, `$`, `directory`, `worktree`), retorno de hooks |
| [Carregamento](refs/carregamento.md) | Como carregar plugins: local (`.opencode/plugins/`, `~/.config/opencode/plugins/`), npm, ordem de carregamento |
| [TypeScript](refs/typescript.md) | Tipagem com `@opencode-ai/plugin`, interface `Plugin` |
| [Dependências](refs/dependencias.md) | Dependências npm externas via `package.json` no diretório de config |

### Hooks e Eventos

| Tópico | Descrição |
|--------|-----------|
| [Eventos](refs/eventos.md) | Todos os 25+ eventos: `session.*`, `tool.execute.*`, `shell.env`, `permission.*`, `file.*`, `message.*`, `lsp.*`, `tui.*`, `command.executed` |
| [Compaction](refs/compaction.md) | `experimental.session.compacting` — injetar contexto na compactação de sessão |

### Ferramentas

| Tópico | Descrição |
|--------|-----------|
| [Ferramentas Nativas](refs/ferramentas.md) | Todas as 13 ferramentas built-in: bash, edit, write, read, grep, glob, lsp, patch, skill, todowrite, webfetch, websearch, question |
| [Ferramentas Personalizadas (plugin)](refs/ferramentas-personalizadas.md) | Custom tools via `tool()` helper dentro de plugins, substituição de ferramentas nativas |
| [Custom Tools (diretório)](refs/custom-tools-dir.md) | Ferramentas via `.opencode/tools/`, múltiplas tools por arquivo, contexto `{agent, sessionID, messageID}` |

### Agentes e Permissões

| Tópico | Descrição |
|--------|-----------|
| [Agentes Customizados](refs/agentes-customizados.md) | Criação de agentes `primary`/`subagent`, configuração JSON e Markdown, opções (temperature, steps, model, hidden, task permission, color) |
| [Permissões](refs/permissoes.md) | Controle `allow`/`ask`/`deny`, regras granulares com glob patterns, `external_directory`, `doom_loop`, tabela completa de chaves |

### Exemplos Práticos

| Tópico | Descrição |
|--------|-----------|
| [Notificações](refs/notificacoes.md) | Notificações do sistema usando hook `event` e `$` (Bun shell) |
| [Proteção de Arquivos](refs/protecao-arquivos.md) | Bloquear leitura/escrita de arquivos sensíveis via `tool.execute.before` |
| [Injetar Env](refs/injetar-env.md) | Injetar variáveis de ambiente em shells via hook `shell.env` |
| [Logging](refs/logging.md) | Log estruturado com `client.app.log()` |
| [Comandos Personalizados](refs/comandos.md) | Comandos `/comando` para TUI, placeholders `$ARGUMENTS`, shell injection, file references |

### Integração

| Tópico | Descrição |
|--------|-----------|
| [SDK](refs/sdk.md) | `@opencode-ai/sdk` — cliente type-safe para servidor OpenCode, APIs de sessão, arquivos, TUI, eventos |
| [Server API](refs/server-api.md) | API HTTP `opencode serve`, OpenAPI spec em `/doc`, todos os endpoints |
| [Skills](refs/skills.md) | Skills de agente via `SKILL.md`, frontmatter, descoberta, permissões por padrão |

## Uso

Clone e consulte offline:

```bash
git clone https://github.com/marcos2872/opencode-plugin-wiki.git
cd opencode-plugin-wiki
```

Ou adicione como submodule em outro projeto:

```bash
git submodule add https://github.com/marcos2872/opencode-plugin-wiki docs/wiki-plugin
```

## Licença

MIT
