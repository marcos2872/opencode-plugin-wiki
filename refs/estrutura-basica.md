# Estrutura básica de plugin

Um plugin do OpenCode é um módulo JavaScript ou TypeScript exportado como função assíncrona. Ao inicializar, o OpenCode chama essa função e combina o objeto retornado como hooks de comportamento.

A função recebe um contexto com informações do projeto, cliente, diretório atual, worktree e shell API do Bun.

```js
export const MeuPlugin = async ({ project, client, $, directory, worktree }) => {
  await client.app.log({
    body: {
      service: "meu-plugin",
      level: "info",
      message: "Plugin inicializado",
    },
  })

  return {
    "session.idle": async ({ event }) => {
      console.log(`Sessão finalizada: ${event.properties.sessionID}`)
    },
  }
}
```

## Contexto recebido

| Campo | Descrição |
|---|---|
| `project` | Informações do projeto atual. |
| `client` | Cliente SDK do OpenCode para chamar APIs do servidor. |
| `$` | Shell API do Bun para executar comandos. |
| `directory` | Diretório de trabalho da sessão. |
| `worktree` | Root do worktree Git, quando aplicável. |
| `serverUrl` | URL da instância do servidor OpenCode. |
| `experimental_workspace` | API experimental para registradores de workspace. |

## Objeto de hooks retornado

Cada propriedade do objeto retornado corresponde a um gancho executado pelo OpenCode. Exemplos comuns:

- `event`: escuta eventos globais.
- `tool`: adiciona ferramentas customizadas.
- `tool.execute.before`: intercepta antes de executar uma ferramenta.
- `tool.execute.after`: observa depois da execução.
- `shell.env`: injeta variáveis em shells.
- `experimental.session.compacting`: customiza a compactação da sessão.

```js
export const MeuPlugin = async ({ project, client, $, directory, worktree }) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        await client.app.log({
          body: {
            service: "meu-plugin",
            level: "info",
            message: "Sessão idle",
            sessionID: event.properties.sessionID,
          },
        })
      }
    },

    "tool.execute.after": async ({ tool, callID }, output) => {
      await client.app.log({
        body: {
          service: "meu-plugin",
          level: "debug",
          message: "Ferramenta finalizada",
          tool,
          callID,
        },
      })
    },
  }
}
```

## Exemplo JavaScript completo

```js
export const MeuPlugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "session.created": async ({ event }) => {
      const { sessionID, info } = event.properties
      await client.app.log({
        body: {
          service: "meu-plugin",
          level: "info",
          message: "Sessão criada",
          sessionID,
          title: info.title,
          directory: info.directory,
        },
      })
    },

    "tui.command.execute": async ({ event }) => {
      if (event.properties.command === "prompt.clear") {
        console.log(`Prompt limpo em ${directory}`)
      }
    },
  }
}
```

## Exemplo TypeScript

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const MeuPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "session.updated": async ({ event }) => {
      await client.app.log({
        body: {
          service: "meu-plugin",
          level: "info",
          message: "Sessão atualizada",
          sessionID: event.properties.info.id,
          title: event.properties.info.title,
        },
      })
    },
  }
}
```

## Pontos importantes

- A função precisa ser `async` ou retornar uma `Promise`.
- O valor retornado deve ser um objeto de hooks.
- Hooks ausentes podem ser omitidos.
- Um erro dentro de um hook pode interromper o fluxo correspondente; trate exceções quando necessário.
- Em TypeScript, use `import type { Plugin } from "@opencode-ai/plugin"` para obter tipagem dos parâmetros e hooks.
