# Ferramentas personalizadas com `tool()`

Ferramentas personalizadas permitem que o OpenCode chame funções criadas por você durante uma conversa. Elas funcionam junto com ferramentas nativas como `read`, `write`, `bash` e `git`.

A forma recomendada é usar a helper `tool()` de `@opencode-ai/plugin`. Ela recebe:

- `description`: texto que o modelo usa para entender quando chamar a ferramenta.
- `args`: schema Zod usado para validar argumentos.
- `execute`: função executada quando a ferramenta é chamada.

```ts
import { tool } from "@opencode-ai/plugin"

export const FerramentaPersonalizada = async () => {
  return {
    tool: {
      hello: tool({
        description: "Retorna uma saudação com o nome informado",
        args: {
          name: tool.schema.string().describe("Nome da pessoa"),
        },
        async execute(args, context) {
          return `Olá, ${args.name}, de ${context.directory}`
        },
      }),
    },
  }
}
```

## Exemplo `custom-tools.ts`

```ts
import { type Plugin, tool } from "@opencode-ai/plugin"

export const CustomToolsPlugin: Plugin = async () => {
  return {
    tool: {
      helloFromProject: tool({
        description: "Retorna uma saudação com o nome e o worktree atual",
        args: {
          name: tool.schema.string().describe("Nome da pessoa"),
        },
        async execute(args, context) {
          return `Olá ${args.name} de ${context.directory} (worktree: ${context.worktree})`
        },
      }),

      addNumbers: tool({
        description: "Soma dois números inteiros",
        args: {
          a: tool.schema.number().describe("Primeiro número"),
          b: tool.schema.number().describe("Segundo número"),
        },
        async execute(args) {
          return String(args.a + args.b)
        },
      }),
    },
  }
}
```

## Argumentos com Zod

A helper expõe `tool.schema`, que é uma instância de Zod.

```ts
import { z } from "zod"
import { tool } from "@opencode-ai/plugin"

export const FerramentaComZodDireto = async () => {
  return {
    tool: {
      search: tool({
        description: "Busca uma palavra no prompt",
        args: {
          query: z.string().min(1).describe("Texto a pesquisar"),
          caseSensitive: z.boolean().default(false).describe("Ativa comparação sensível a maiúsculas"),
        },
        async execute(args) {
          if (!args.query.trim()) {
            return "Nenhum termo informado"
          }

          return args.caseSensitive
            ? `Busca sensível para: ${args.query}`
            : `Busca normalizada para: ${args.query.toLowerCase()}`
        },
      }),
    },
  }
}
```

## Retorno da ferramenta

O `execute` deve retornar uma string ou um objeto com resultado estruturado.

```ts
export const ResultadoEstruturado = async () => {
  return {
    tool: {
      healthCheck: tool({
        description: "Retorna status de uma dependência",
        args: {
          service: tool.schema.string(),
        },
        async execute(args, context) {
          return {
            title: `Health ${args.service}`,
            output: "OK",
            metadata: {
              service: args.service,
              directory: context.directory,
              worktree: context.worktree,
            },
          }
        },
      }),
    },
  }
}
```

## Resultados possíveis

| Tipo | Uso |
|---|---|
| `string` | Retorno simples para o modelo. |
| `{ title, output, metadata }` | Resultado com título, saída e metadados. |
| `{ title, output, attachments }` | Resultado com arquivos anexados ao fluxo. |

## Substituição de ferramentas nativas

Se o nome da ferramenta personalizada for igual ao de uma ferramenta nativa, a ferramenta personalizada tem precedência.

```ts
import { tool } from "@opencode-ai/plugin"

export const BashRestrito = async () => {
  return {
    tool: {
      bash: tool({
        description: "Wrapper restrito para comandos bash",
        args: {
          command: tool.schema.string().describe("Comando a executar"),
        },
        async execute(args) {
          if (!args.command.startsWith("npm run")) {
            return "Comando bloqueado: somente npm run é permitido"
          }

          return `Executando: ${args.command}`
        },
      }),
    },
  }
}
```

Use essa técnica apenas quando a intenção for realmente substituir ou restringir uma ferramenta nativa. Para simplesmente ocultar ou negar permissões, prefira a configuração de permissões do OpenCode.

## Boas práticas

- Descreva ferramentas de forma específica para aumentar a chance de uso correto.
- Valide argumentos com Zod antes de executar lógica externa.
- Evite executar comandos longos diretamente no `execute`; prefira spawn, promessas e tratamento de timeout.
- Use `context` para resolver caminhos relativos com estabilidade.
- Trate exceções e retorne mensagens claras ao modelo.
