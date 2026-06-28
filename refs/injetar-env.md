# Injeção de variáveis de ambiente com `shell.env`

O hook `shell.env` injeta variáveis em todos os shells executados pelo OpenCode, incluindo ferramentas e terminais interativos. Ele é útil para propagar contexto da sessão, raiz do projeto, identificadores e configurações de ambiente.

```js
export const InjectEnvPlugin = async () => {
  return {
    "shell.env": async (input, output) => {
      output.env.MY_API_KEY = "secret"
      output.env.PROJECT_ROOT = input.cwd
    },
  }
}
```

## Entrada do hook

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `cwd` | `string` | Sim | Diretório de trabalho do shell. |
| `sessionID` | `string` | Não | ID da sessão ativa. |
| `callID` | `string` | Não | ID da chamada de ferramenta ou shell. |

## Saída do hook

A saída é um objeto com `env`, um mapa de variáveis de ambiente.

```ts
type ShellEnvOutput = {
  env: Record<string, string>
}
```

## Exemplo prático `inject-env.js`

```js
export const InjectEnvPlugin = async ({ project, directory, worktree }) => {
  return {
    "shell.env": async (input, output) => {
      output.env.OPENCODE_PLUGIN_VERSION = "1.0.0"
      output.env.OPENCODE_PLUGIN_PROJECT_ID = project.id
      output.env.OPENCODE_PLUGIN_PROJECT_NAME = project.name ?? "sem-nome"
      output.env.OPENCODE_PLUGIN_WORKTREE = worktree
      output.env.OPENCODE_PLUGIN_CWD = input.cwd
      output.env.OPENCODE_PLUGIN_SESSION_ID = input.sessionID ?? "sem-sessao"

      if (output.env.OPENCODE_PLUGIN_SESSION_ID !== "sem-sessao") {
        output.env.OPENCODE_PLUGIN_CONTEXT = "session-active"
      } else {
        output.env.OPENCODE_PLUGIN_CONTEXT = "no-session"
      }
    },
  }
}
```

## Injetando dados do projeto

```js
export const ProjectEnvPlugin = async ({ project }) => {
  return {
    "shell.env": async (input, output) => {
      output.env.OPENCODE_PROJECT_ID = project.id
      output.env.OPENCODE_PROJECT_WORKTREE = project.worktree
      output.env.OPENCODE_PROJECT_VCS = project.vcs ?? "unknown"
    },
  }
}
```

## Usando em comandos personalizados

Depois de injetar variáveis, ferramentas e shells podem utilizá-las:

```js
export const RunWithContext = async ({ $ }) => {
  return {
    tool: {
      printEnv: await tool({
        description: "Imprime variáveis de ambiente do OpenCode",
        args: {},
        async execute(args, context) {
          const result = await $`echo "CWD=${process.env.OPENCODE_PLUGIN_CWD}" "PROJECT=${process.env.OPENCODE_PROJECT_ID}"`
          return result.text()
        },
      }),
    },
  }
}
```

## Boas práticas

- Evite injetar secrets diretamente no código do plugin.
- Prefira valores derivados de contexto e variáveis já existentes.
- Use nomes de variáveis com prefixo para evitar colisões.
- Trate sessões sem `sessionID` se o comando puder rodar fora de uma sessão.
