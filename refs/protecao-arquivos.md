# Proteção de arquivos com `tool.execute.before`

O hook `tool.execute.before` é executado antes de uma ferramenta nativa rodar. Ele pode modificar `output.args` ou bloquear a execução lançando erro.

Use esse hook para políticas de segurança, bloqueio de arquivos sensíveis e validação antes da execução de ferramentas.

```js
export const EnvProtection = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "read" && output.args.filePath.includes(".env")) {
        throw new Error("Do not read .env files")
      }
    },
  }
}
```

## Bloquear leitura de `.env`

```js
export const BlockDotEnvRead = async ({}) => {
  return {
    "tool.execute.before": async (input, output) => {
      const filePath = output.args?.filePath ?? ""

      if (input.tool === "read" && /(^|\/)\.env($|\.|$)/.test(filePath)) {
        throw new Error("Bloqueado: arquivos .env não podem ser lidos")
      }
    },
  }
}
```

## Bloquear escrita em arquivos protegidos

```js
export const BlockProtectedWrites = async ({}) => {
  return {
    "tool.execute.before": async (input, output) => {
      const filePath = output.args?.filePath ?? ""

      if (input.tool === "write" && /(^|\/)package-lock\.json($)/.test(filePath)) {
        throw new Error("Bloqueado: package-lock.json não pode ser escrito diretamente")
      }
    },
  }
}
```

## Modificar argumentos antes da execução

`output.args` pode ser alterado para normalizar comportamento.

```js
export const SanitizaReadPath = async () => {
  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool === "read") {
        output.args.filePath = output.args.filePath.trim()
      }
    },
  }
}
```

## Exemplo de política completa

```js
export const FileProtectionPlugin = async ({}) => {
  return {
    "tool.execute.before": async (input, output) => {
      const filePath = output.args?.filePath ?? ""

      if (input.tool === "read" && /(^|\/)\.env($|\.|$)/.test(filePath)) {
        throw new Error("Bloqueado: leitura de arquivos .env não permitida")
      }

      if (input.tool === "write" && filePath.includes(".env")) {
        throw new Error("Bloqueado: escrita em arquivos .env não permitida")
      }

      if (input.tool === "bash" && /(^|\\s)--password=/.test(output.args?.command ?? "")) {
        throw new Error("Bloqueado: passagem de senha por argumento de comando")
      }
    },
  }
}
```

## Boas práticas

- Bloqueie em `tool.execute.before`; `tool.execute.after` é tarde demais para impedir a ação.
- Use mensagens claras para o modelo explicar por que a ferramenta falhou.
- Prefira expressões regulares simples e previsíveis para padrões de arquivos.
- Registre decisões de bloqueio com `client.app.log()` se fizer sentido para auditoria.
- Evite depender de nomes de arquivos em caminhos absolutos sem normalização.
