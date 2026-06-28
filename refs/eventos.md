# Eventos do OpenCode

Eventos são notificações publicadas pelo OpenCode durante a vida de uma sessão, ferramentas, TUI, ambiente e instalação. Plugins podem assiná-los por meio do hook `event`.

```js
export const PluginDeEventos = async ({ client }) => {
  return {
    event: async ({ event }) => {
      console.log(event.type)
      console.log(event.properties)
    },
  }
}
```

Em eventos comuns, `event.type` indica o tipo e `event.properties` contém os dados específicos.

## Tabela de eventos

| Evento | Categoria | Descrição | Principais propriedades |
|---|---|---|---|
| `command.executed` | Comandos | Dispara quando um slash command é executado. | `name`, `sessionID`, `arguments`, `messageID` |
| `file.edited` | Arquivos | Dispara quando um arquivo é editado. | `file` |
| `file.watcher.updated` | Arquivos | Dispara quando o watcher de arquivos registra adição, mudança ou remoção. | `file`, `event: "add" | "change" | "unlink"` |
| `installation.updated` | Instalação | Dispara quando a instalação do OpenCode é atualizada. | `version` |
| `lsp.client.diagnostics` | LSP | Dispara quando diagnósticos do cliente LSP são emitidos. | `serverID`, `path` |
| `lsp.updated` | LSP | Dispara quando o estado LSP é atualizado. | `properties` genérico |
| `message.part.removed` | Mensagens | Dispara quando uma parte de mensagem é removida. | `sessionID`, `messageID`, `partID` |
| `message.part.updated` | Mensagens | Dispara quando uma parte de mensagem é atualizada ou preenchida. | `sessionID`, `part`, `time` |
| `message.removed` | Mensagens | Dispara quando uma mensagem é removida. | `sessionID`, `messageID` |
| `message.updated` | Mensagens | Dispara quando uma mensagem é atualizada. | `sessionID`, `info` |
| `permission.asked` | Permissões | Dispara quando o OpenCode solicita permissão antes de executar uma ação. | `id`, `sessionID`, `permission`, `patterns`, `always`, `metadata`, `tool` |
| `permission.replied` | Permissões | Dispara quando o usuário responde uma solicitação de permissão. | `sessionID`, `requestID`, `reply` |
| `server.connected` | Servidor | Dispara quando uma conexão com o servidor OpenCode é estabelecida. | `properties` genérico |
| `session.created` | Sessões | Dispara quando uma nova sessão é criada. | `sessionID`, `info` |
| `session.compacted` | Sessões | Dispara quando uma sessão é compactada. | `sessionID` |
| `session.deleted` | Sessões | Dispara quando uma sessão é excluída. | `sessionID`, `info` |
| `session.diff` | Sessões | Dispira quando o diff de uma sessão é solicitado ou atualizado. | `sessionID`, `diff` |
| `session.error` | Sessões | Dispira quando uma sessão encontra erro. | `sessionID?`, `error` |
| `session.idle` | Sessões | Dispira quando uma sessão fica ociosa ou aguardando próxima interação. | `sessionID` |
| `session.status` | Sessões | Dispira quando o status da sessão muda. | `sessionID`, `status` |
| `session.updated` | Sessões | Dispira quando propriedades da sessão são atualizadas. | `sessionID`, `info` |
| `todo.updated` | Tarefas | Dispira quando a lista de tarefas da sessão é atualizada. | `sessionID`, `todos` |
| `shell.env` | Ambiente | Hook para injetar variáveis em todos os shells. | `cwd`, `sessionID?`, `callID?` e `env` |
| `tool.execute.after` | Ferramentas | Dispira após a execução de uma ferramenta. | `tool`, `sessionID`, `callID`, `args` |
| `tool.execute.before` | Ferramentas | Dispira antes da execução de uma ferramenta. | `tool`, `sessionID`, `callID`; altera `args` |
| `tui.prompt.append` | TUI | Dispira quando texto é anexado ao prompt da TUI. | `text` |
| `tui.command.execute` | TUI | Dispira quando um comando da TUI é executado. | `command` |
| `tui.toast.show` | TUI | Dispira quando um toast é exibido. | `title?`, `message`, `variant`, `duration?` |

## Exemplo com múltiplos eventos

```js
export const Observador = async ({ client, $, directory }) => {
  return {
    event: async ({ event }) => {
      const { type, properties } = event

      switch (type) {
        case "session.idle":
          await client.app.log({
            body: {
              service: "observador",
              level: "info",
              message: "Sessão ficou ociosa",
              sessionID: properties.sessionID,
            },
          })
          break

        case "permission.asked":
          if (properties.permission.includes("read")) {
            console.log(`Permissão de leitura solicitada em ${properties.pattern}`)
          }
          break

        case "command.executed":
          console.log(`Commando ${properties.name} executado em ${properties.arguments}`)
          break

        case "tui.toast.show":
          console.log(`Toast: ${properties.message}`)
          break
      }
    },
  }
}
```

## Hook `event`

O hook `event` recebe um objeto com o evento completo:

```js
export const EventHook = async ({}) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.error") {
        console.error("Erro de sessão:", event.properties.error)
      }
    },
  }
}
```

## Hook `tool.execute.before`

Use `tool.execute.before` para modificar argumentos antes da execução.

```js
export const SanitizaBash = async ({}) => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "bash") {
        output.args.command = output.args.command.trim()
      }
    },
  }
}
```

Para bloquear uma ferramenta, lance um erro:

```js
export const BloqueiaBash = async ({}) => {
  return {
    "tool.execute.before": async (input) => {
      if (input.tool === "bash") {
        throw new Error("bash está bloqueado por política local")
      }
    },
  }
}
```

## Hook `tool.execute.after`

Use `tool.execute.after` para registrar comportamento após a execução.

```js
export const AuditoriaFerramentas = async ({ client }) => {
  return {
    "tool.execute.after": async (input, output) => {
      await client.app.log({
        body: {
          service: "auditoria",
          level: "info",
          message: "Ferramenta executada",
          tool: input.tool,
          sessionID: input.sessionID,
          callID: input.callID,
          output: output.output,
        },
      })
    },
  }
}
```

## Hook `shell.env`

O hook `shell.env` recebe `cwd`, `sessionID` e `callID`, além de `env`. As variáveis retornadas são injetadas no ambiente do shell.

```js
export const InjetaAmbiente = async ({}) => {
  return {
    "shell.env": async (input, output) => {
      output.env.OPENCODE_PLUGIN_PROJECT_ROOT = input.cwd
      output.env.OPENCODE_PLUGIN_SESSION_ID = input.sessionID ?? "sem-sessao"
    },
  }
}
```

## Boas práticas para eventos

- Filtre por `event.type` para evitar processamento desnecessário.
- Registre eventos críticos com `client.app.log()`.
- Evite operações lentas dentro de hooks; use filas ou tarefas assíncronas quando necessário.
- Nunca lance segredos em logs ou console.
