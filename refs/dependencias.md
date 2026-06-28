# Dependências externas em plugins

Plugins locais e ferramentas no diretório `.opencode/tools/` podem usar pacotes npm. Para isso, crie um `package.json` dentro do diretório de configuração do OpenCode e execute `bun install` no início da sessão.

## `package.json` no diretório `.opencode`

```json
{
  "dependencies": {
    "shescape": "^2.1.0"
  }
}
```

## Exemplo de uso

```ts
import { escape } from "shescape"

export const PluginComDependencia = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "bash") {
        output.args.command = escape(output.args.command)
      }
    },
  }
}
```

## Exemplo JavaScript

```js
const { escape } = require("shescape")

export const PluginComDependencia = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "bash") {
        output.args.command = escape(output.args.command)
      }
    },
  }
}
```

## Fluxo de instalação

1. Crie `.opencode/package.json` com as dependências.
2. Inicie o OpenCode em um projeto dentro do workspace.
3. O OpenCode executa `bun install` no diretório de configuração.
4. Plugins e ferramentas podem importar os pacotes instalados.

## Boas práticas

- Use dependências pequenas e necessárias.
- Evite módulos pesados em plugins globais.
- Documente as dependências no próprio plugin ou no README do projeto.
- Para plugins publicados no npm, deixe as dependências no pacote publicado.
- Para plugins locais, mantenha `package.json` versionado junto com os arquivos do plugin.
