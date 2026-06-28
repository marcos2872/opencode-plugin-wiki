# Notificações via eventos e `$` do Bun

Plugins podem enviar notificações do sistema quando eventos importantes ocorrem. O exemplo usa o hook `event` e a shell API `$` do Bun para chamar ferramentas nativas do sistema operacional.

```js
export const NotificationPlugin = async ({ $ }) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        await $`osascript -e 'display notification "Session completed!" with title "opencode"'`
      }
    },
  }
}
```

## Exemplo `notification.js`

```js
export const NotificationPlugin = async ({ client, $ }) => {
  return {
    event: async ({ event }) => {
      const { type, properties } = event

      if (type === "session.idle") {
        await sendNotification("opencode", "Sessão finalizada", "info")
      }

      if (type === "session.error") {
        await sendNotification("opencode", "Erro na sessão", "error")
      }

      if (type === "permission.asked") {
        await sendNotification("opencode", "Permissão solicitada", "warning")
      }
    },
  }
}

async function sendNotification(title, message, variant = "info") {
  const os = process.platform

  if (os === "darwin") {
    const escapedTitle = title.replace(/'/g, "\\'")
    const escapedMessage = message.replace(/'/g, "\\'")
    await $`osascript -e 'display notification "${escapedMessage}" with title "${escapedTitle}"'`
    return
  }

  if (os === "linux") {
    await $`notify-send ${JSON.stringify(title)} ${JSON.stringify(message)}`
    return
  }

  if (os === "win32") {
    await $`powershell -NoProfile -Command "New-Object -ComObject WScript.Shell | % { $_.Popup(${JSON.stringify(message)}, 5, ${JSON.stringify(title)}); exit }"`
  }
}
```

## Usando logs como complemento

```js
export const NotificacaoComLog = async ({ client, $ }) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        await client.app.log({
          body: {
            service: "notificacao",
            level: "info",
            message: "Sessão idle",
            sessionID: event.properties.sessionID,
          },
        })

        await $`notify-send "opencode" "Sessão idle" -t 4000`
      }
    },
  }
}
```

## Boas práticas

- Verifique o sistema operacional antes de chamar ferramentas específicas.
- Evite notificar eventos muito frequentes para não poluir a experiência do usuário.
- Use `duration` e `variant` quando a UI do OpenCode puder lidar com toasts.
- Não use notificações para expor conteúdo sensível da sessão.
