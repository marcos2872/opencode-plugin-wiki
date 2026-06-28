# Logging estruturado

Plugins devem registrar eventos observáveis com `client.app.log()` em vez de depender apenas de `console.log`. Logs estruturados ajudam a depurar comportamento do plugin, auditoria de sessão e integração com ferramentas de observabilidade.

## Exemplo básico

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const PluginComLogs: Plugin = async ({ client }) => {
  await client.app.log({
    body: {
      service: "meu-plugin",
      level: "info",
      message: "Plugin inicializado",
      extra: {
        environment: "development",
      },
    },
  })

  return {
    "session.idle": async ({ event }) => {
      await client.app.log({
        body: {
          service: "meu-plugin",
          level: "debug",
          message: "Sessão ficou ociosa",
          sessionID: event.properties.sessionID,
        },
      })
    },
  }
}
```

## Níveis disponíveis

| Nível | Uso recomendado |
|---|---|
| `debug` | Detalhes técnicos para depuração. |
| `info` | Eventos importantes do fluxo normal. |
| `warn` | Situações inesperadas, mas recuperáveis. |
| `error` | Falhas que afetam o plugin ou a sessão. |

## Exemplo com tratamento de erro

```js
export const PluginComErro = async ({ client, $ }) => {
  return {
    "session.created": async ({ event }) => {
      try {
        const { sessionID, info } = event.properties

        await client.app.log({
          body: {
            service: "meu-plugin",
            level: "info",
            message: "Criando alerta de sessão",
            sessionID,
            title: info.title,
          },
        })

        await $`echo "Nova sessão: ${info.title}"`
      } catch (error) {
        await client.app.log({
          body: {
            service: "meu-plugin",
            level: "error",
            message: "Falha ao criar alerta",
            sessionID: event.properties.sessionID,
            error: error instanceof Error ? error.message : String(error),
          },
        })
      }
    },
  }
}
```

## Payload do log

O corpo do log é enviado como:

```ts
{
  service: string
  level: "debug" | "info" | "warn" | "error"
  message: string
  extra?: Record<string, unknown>
}
```

## Boas práticas

- Inclua `service` sempre para identificar o plugin.
- Inclua `sessionID` quando o evento estiver associado a uma sessão.
- Não registre tokens, chaves de API, senhas, cookies ou dados sensíveis.
- Use `debug` apenas para informações verbosas.
- Use `error` para falhas que precisam aparecer em auditoria ou depuração.
