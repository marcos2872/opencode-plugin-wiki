# API HTTP do servidor OpenCode

O comando `opencode serve` inicia um servidor HTTP headless que expõe endpoints OpenAPI. Ele é usado por clientes externos, SDKs, integrações e ferramentas programáticas.

## Iniciar servidor

```bash
opencode serve --port 4096 --hostname 127.0.0.1
```

## Opções

| Opção | Padrão | Descrição |
|---|---|---|
| `--port` | `4096` | Porta de escuta. |
| `--hostname` | `127.0.0.1` | Hostname de escuta. |
| `--mdns` | `false` | Habilita descoberta por mDNS. |
| `--mdns-domain` | `opencode.local` | Domínio mDNS personalizado. |
| `--cors` | `[]` | Origens permitidas; pode ser repetido. |

Exemplo com CORS:

```bash
opencode serve --cors http://localhost:5173 --cors https://app.example.com
```

## Autenticação

A proteção por senha é feita com variáveis de ambiente. O usuário padrão é `opencode`, mas pode ser sobrescrito com `OPENCODE_SERVER_USERNAME`.

```bash
OPENCODE_SERVER_PASSWORD=senha opencode serve
```

Também é possível definir:

```bash
OPENCODE_SERVER_USERNAME=usuario OPENCODE_SERVER_PASSWORD=senha opencode serve
```

## Especificação OpenAPI

A especificação OpenAPI 3.1 está disponível em:

```text
/doc
```

Exemplo:

```text
http://localhost:4096/doc
```

## Endpoints

### Global

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/global/health` | Saúde e versão. |
| `GET` | `/global/event` | Eventos globais via SSE. |

### Project

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/project` | Lista projetos. |
| `GET` | `/project/current` | Projeto atual. |

### Path & VCS

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/path` | Caminho atual. |
| `GET` | `/vcs` | Informações VCS. |

### Instance

| Método | Caminho | Descrição |
|---|---|---|
| `POST` | `/instance/dispose` | Dispõe a instância atual. |

### Config

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/config` | Config atual. |
| `PATCH` | `/config` | Atualiza config. |
| `GET` | `/config/providers` | Provedores e modelos padrão. |

### Provider

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/provider` | Lista provedores. |
| `GET` | `/provider/auth` | Métodos de autenticação. |
| `POST` | `/provider/{id}/oauth/authorize` | Autoriza OAuth. |
| `POST` | `/provider/{id}/oauth/callback` | Callback OAuth. |

### Sessions

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/session` | Lista sessões. |
| `POST` | `/session` | Cria sessão. |
| `GET` | `/session/status` | Status de sessões. |
| `GET` | `/session/:id` | Sessão. |
| `DELETE` | `/session/:id` | Exclui sessão. |
| `PATCH` | `/session/:id` | Atualiza sessão. |
| `GET` | `/session/:id/children` | Filhos. |
| `GET` | `/session/:id/todo` | Tarefas. |
| `POST` | `/session/:id/init` | Inicializa app. |
| `POST` | `/session/:id/fork` | Forca sessão. |
| `POST` | `/session/:id/abort` | Aborta sessão. |
| `POST` | `/session/:id/share` | Compartilha sessão. |
| `DELETE` | `/session/:id/share` | Remove compartilhamento. |
| `GET` | `/session/:id/diff` | Diff da sessão. |
| `POST` | `/session/:id/summarize` | Resume sessão. |
| `POST` | `/session/:id/revert` | Reverte mensagem. |
| `POST` | `/session/:id/unrevert` | Desfaz reversões. |
| `POST` | `/session/:id/permissions/:permissionID` | Responde permissão. |

### Messages

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/session/:id/message` | Lista mensagens. |
| `POST` | `/session/:id/message` | Envia mensagem e espera resposta. |
| `GET` | `/session/:id/message/:messageID` | Mensagem detalhada. |
| `POST` | `/session/:id/prompt_async` | Envia mensagem sem espera. |
| `POST` | `/session/:id/command` | Executa slash command. |
| `POST` | `/session/:id/shell` | Executa shell. |

### Commands

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/command` | Lista comandos. |

### Files

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/find?pattern=<pat>` | Busca texto. |
| `GET` | `/find/file?query=<q>` | Busca arquivos. |
| `GET` | `/find/symbol?query=<q>` | Busca símbolos. |
| `GET` | `/file?path=<path>` | Lista arquivos e diretórios. |
| `GET` | `/file/content?path=<p>` | Lê arquivo. |
| `GET` | `/file/status` | Status de rastreamento. |

Parâmetros de `/find/file`:

- `query` — termo de busca.
- `type` — `file` ou `directory`.
- `directory` — raiz alternativa.
- `limit` — limite 1–200.
- `dirs` — flag legado.

### Tools experimental

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/experimental/tool/ids` | Lista IDs de ferramentas. |
| `GET` | `/experimental/tool?provider=<p>&model=<m>` | Lista ferramentas por provedor e modelo. |

### LSP, Formatters & MCP

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/lsp` | Status LSP. |
| `GET` | `/formatter` | Status formatter. |
| `GET` | `/mcp` | Status MCP. |
| `POST` | `/mcp` | Adiciona MCP dinamicamente. |

### Agents

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/agent` | Lista agentes. |

### Logging

| Método | Caminho | Descrição |
|---|---|---|
| `POST` | `/log` | Escreve log com `{ service, level, message, extra? }`. |

### TUI

| Método | Caminho | Descrição |
|---|---|---|
| `POST` | `/tui/append-prompt` | Anexa texto ao prompt. |
| `POST` | `/tui/open-help` | Abre ajuda. |
| `POST` | `/tui/open-sessions` | Abre seletor de sessões. |
| `POST` | `/tui/open-themes` | Abre seletor de temas. |
| `POST` | `/tui/open-models` | Abre seletor de modelos. |
| `POST` | `/tui/submit-prompt` | Envia prompt. |
| `POST` | `/tui/clear-prompt` | Limpa prompt. |
| `POST` | `/tui/execute-command` | Executa comando. |
| `POST` | `/tui/show-toast` | Exibe toast. |
| `GET` | `/tui/control/next` | Aguarda próximo controle. |
| `POST` | `/tui/control/response` | Responde controle. |

### Auth

| Método | Caminho | Descrição |
|---|---|---|
| `PUT` | `/auth/:id` | Define credenciais. |

### Events

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/event` | Eventos via stream. |

### Docs

| Método | Caminho | Descrição |
|---|---|---|
| `GET` | `/doc` | Especificação OpenAPI. |

## Exemplos cURL

```bash
curl http://localhost:4096/global/health
```

Criar sessão:

```bash
curl -X POST http://localhost:4096/session \
  -H 'Content-Type: application/json' \
  -d '{"title":"Sessão exemplo"}'
```

Enviar mensagem:

```bash
curl -X POST http://localhost:4096/session/{sessionID}/message \
  -H 'Content-Type: application/json' \
  -d '{
    "parts": [{"type":"text","text":"Explique como funciona o SDK"}]
  }'
```

## Boas práticas

- Mantenha `OPENCODE_SERVER_PASSWORD` em ambiente seguro.
- Use `/doc` para gerar clientes.
- Prefira SDK para chamadas estruturadas.
- Use `/event` para integrações em tempo real.
- Valide respostas e trate erros HTTP.
