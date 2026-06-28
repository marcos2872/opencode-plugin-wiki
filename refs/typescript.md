# TypeScript em plugins

Plugins em TypeScript recebem tipagem com o tipo `Plugin` de `@opencode-ai/plugin`. Isso melhora a segurança dos parâmetros, hooks, ferramentas e retorno.

## Instalação

```bash
npm install -D @opencode-ai/plugin
```

## Exemplo mínimo

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const MyPlugin: Plugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "session.updated": async ({ event }) => {
      await client.app.log({
        body: {
          service: "meu-plugin-ts",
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

## Tipagem com ferramentas

A helper `tool` inferência de argumentos a partir do schema Zod.

```ts
import { tool, type Plugin } from "@opencode-ai/plugin"

export const PluginComFerramentas: Plugin = async () => {
  return {
    tool: {
      greet: tool({
        description: "Retorna uma saudação com nome e ano",
        args: {
          name: tool.schema.string().min(1),
          year: tool.schema.number().min(2000),
        },
        async execute(args, context) {
          return `Olá, ${args.name}! ${args.year} em ${context.directory}`
        },
      }),
    },
  }
}
```

## Contexto da ferramenta

```ts
import { tool } from "@opencode-ai/plugin"

export const ToolContextExample = async () => {
  return {
    tool: {
      projectInfo: tool({
        description: "Retorna informações do contexto da sessão",
        args: {},
        async execute(args, context) {
          const {
            sessionID,
            messageID,
            agent,
            directory,
            worktree,
            metadata,
            ask,
            abort,
          } = context

          metadata({ title: "Project info", metadata: { sessionID, agent } })
          ask({
            permission: "read:notes",
            patterns: ["notes/**"],
            always: ["notes/allowed.txt"],
            metadata: { reason: "exemplo" },
          })
          return `Session: ${sessionID}\nAgent: ${agent}\nDirectory: ${directory}\nWorktree: ${worktree}`
        },
      }),
    },
  }
}
```

## `tsconfig.json` recomendado

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

## Boas práticas

- Use `type { Plugin }` para evitar dependência de runtime desnecessária.
- Use `tool.schema` para validar argumentos.
- Prefira `import type` para tipos.
- Mantenha hooks simples e tipados.
- Teste a compilação com `tsc --noEmit`.
