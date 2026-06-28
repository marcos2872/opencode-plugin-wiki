# SDK OpenCode: `@opencode-ai/sdk`

O SDK do OpenCode é um cliente JavaScript/TypeScript para interagir programaticamente com o servidor OpenCode. Ele expõe APIs para sessões, mensagens, arquivos, TUI, autenticação, eventos, config e projeção de projeto.

## Instalação

```bash
npm install @opencode-ai/sdk
```

## Criar instância completa

`createOpencode()` inicia um servidor e retorna o cliente.

```ts
import { createOpencode } from "@opencode-ai/sdk"

const { client } = await createOpencode()
console.log(client.server.url)
```

## Opções de `createOpencode`

| Opção | Tipo | Padrão | Descrição |
|---|---|---|---|
| `hostname` | `string` | `127.0.0.1` | Hostname do servidor. |
| `port` | `number` | `4096` | Porta do servidor. |
| `signal` | `AbortSignal` | `undefined` | Sinal para cancelamento. |
| `timeout` | `number` | `5000` | Timeout em ms para iniciar o servidor. |
| `config` | `Config` | `{}` | Configuração inline para sobrescrever ou adicionar valores. |

## Criar cliente apenas

`createOpencodeClient()` conecta a uma instância já existente.

```ts
import { createOpencodeClient } from "@opencode-ai/sdk"

const client = createOpencodeClient({
  baseUrl: "http://localhost:4096",
})
```

## Opções de `createOpencodeClient`

| Opção | Tipo | Padrão | Descrição |
|---|---|---|---|
| `baseUrl` | `string` | `http://localhost:4096` | URL do servidor. |
| `fetch` | `function` | `globalThis.fetch` | Fetch customizado. |
| `parseAs` | `string` | `auto` | Modo de parsing da resposta. |
| `responseStyle` | `string` | `fields` | Retorna `data` ou `fields`. |
| `throwOnError` | `boolean` | `false` | Lança erros em vez de retornar. |

## APIs globais

| Método | Descrição | Exemplo |
|---|---|---|
| `global.health()` | Verifica saúde e versão do servidor. | `await client.global.health()` |

```ts
const health = await client.global.health()
console.log(health.data.version)
```

## App

| Método | Descrição |
|---|---|
| `app.log()` | Escreve log estruturado. |
| `app.agents()` | Lista agentes disponíveis. |

```ts
await client.app.log({
  body: {
    service: "my-app",
    level: "info",
    message: "Operation completed",
  },
})

const agents = await client.app.agents()
```

## Project

| Método | Descrição |
|---|---|
| `project.list()` | Lista projetos. |
| `project.current()` | Obtém projeto atual. |

```ts
const projects = await client.project.list()
const currentProject = await client.project.current()
```

## Path

| Método | Descrição |
|---|---|
| `path.get()` | Obtém caminho atual. |

```ts
const pathInfo = await client.path.get()
```

## Config

| Método | Descrição |
|---|---|
| `config.get()` | Obtém config. |
| `config.providers()` | Lista provedores e modelos padrão. |

```ts
const config = await client.config.get()
const providers = await client.config.providers()
```

## Sessions

| Método | Descrição |
|---|---|
| `session.list()` | Lista sessões. |
| `session.get({ path })` | Obtém sessão. |
| `session.children({ path })` | Lista filhos. |
| `session.create({ body })` | Cria sessão. |
| `session.delete({ path })` | Exclui sessão. |
| `session.update({ path, body })` | Atualiza sessão. |
| `session.init({ path, body })` | Inicializa análise de app. |
| `session.abort({ path })` | Aborta sessão. |
| `session.share({ path })` | Compartilha sessão. |
| `session.unshare({ path })` | Remove compartilhamento. |
| `session.summarize({ path, body })` | Resume sessão. |
| `session.messages({ path })` | Lista mensagens. |
| `session.message({ path })` | Obtém mensagem. |
| `session.prompt({ path, body })` | Envia prompt. |
| `session.command({ path, body })` | Executa comando. |
| `session.shell({ path, body })` | Executa shell. |
| `session.revert({ path, body })` | Reverte mensagem. |
| `session.unrevert({ path })` | Desfaz reversão. |
| `postSessionByIdPermissionsByPermissionId({ path, body })` | Responde permissão. |

```ts
const session = await client.session.create({
  body: { title: "My session" },
})

const result = await client.session.prompt({
  path: { id: session.id },
  body: {
    parts: [{ type: "text", text: "Hello!" }],
  },
})
```

## Files

| Método | Descrição |
|---|---|
| `find.text({ query })` | Busca texto em arquivos. |
| `find.files({ query })` | Busca arquivos e diretórios. |
| `find.symbols({ query })` | Busca símbolos. |
| `file.read({ query })` | Lê arquivo. |
| `file.status({ query? })` | Status de arquivos rastreados. |

```ts
const textResults = await client.find.text({
  query: { pattern: "function.*opencode" },
})
const content = await client.file.read({
  query: { path: "src/index.ts" },
})
```

## TUI

| Método | Descrição |
|---|---|
| `tui.appendPrompt({ body })` | Anexa texto ao prompt. |
| `tui.openHelp()` | Abre ajuda. |
| `tui.openSessions()` | Abre seletor de sessões. |
| `tui.openThemes()` | Abre seletor de temas. |
| `tui.openModels()` | Abre seletor de modelos. |
| `tui.submitPrompt()` | Envia prompt. |
| `tui.clearPrompt()` | Limpa prompt. |
| `tui.executeCommand({ body })` | Executa comando. |
| `tui.showToast({ body })` | Exibe toast. |

```ts
await client.tui.showToast({
  body: {
    message: "Task completed",
    variant: "success",
  },
})
```

## Auth

| Método | Descrição |
|---|---|
| `auth.set({ ... })` | Define credenciais de autenticação. |

```ts
await client.auth.set({
  path: { id: "anthropic" },
  body: {
    type: "api",
    key: "sua-chave",
  },
})
```

## Events

| Método | Descrição |
|---|---|
| `event.subscribe()` | Assina stream de eventos. |

```ts
const events = await client.event.subscribe()
for await (const event of events.stream) {
  console.log(event.type, event.properties)
}
```

## Saída estruturada

Use `format` com `json_schema` para forçar saída JSON validada.

```ts
const result = await client.session.prompt({
  path: { id: sessionId },
  body: {
    parts: [{ type: "text", text: "List the company and founding year." }],
    format: {
      type: "json_schema",
      schema: {
        type: "object",
        properties: {
          company: { type: "string" },
          founded: { type: "number" },
        },
        required: ["company", "founded"],
      },
      retryCount: 2,
    },
  },
})

console.log(result.data.info.structured_output)
```

## Boas práticas

- Use `createOpencodeClient()` quando o servidor já está rodando.
- Prefira `baseUrl` explícito em integrações externas.
- Use `throwOnError` se preferir exceções a respostas de erro embutidas.
- Trate `StructuredOutputError` quando usar saída estruturada.
- Use eventos para integração em tempo real.
