# Ferramentas no diretório `.opencode/tools/`

Ferramentas standalone podem ser colocadas diretamente em `.opencode/tools/` ou `~/.config/opencode/tools/`. Elas são carregadas sem precisar estar dentro de um plugin.

A forma mais comum é criar um arquivo com uma exportação padrão usando `tool()`.

## Estrutura simples

```text
<projeto>/.opencode/tools
  add.py
  python-add.ts
```

## Exemplo Python

Crie o script Python:

```python
import sys
a = int(sys.argv[1])
b = int(sys.argv[2])
print(a + b)
```

Crie o wrapper TypeScript:

```ts
import { tool } from "@opencode-ai/plugin"
import path from "path"

export default tool({
  description: "Add two numbers using Python",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args, context) {
    const script = path.join(context.worktree, ".opencode/tools/add.py")
    const result = await Bun.$`python3 ${script} ${args.a} ${args.b}`.text()
    return result.trim()
  },
})
```

## Múltiplos exports por arquivo

Você pode exportar várias ferramentas de um mesmo arquivo. Cada exportação vira uma ferramenta com nome `<filename>_<exportname>`.

```ts
import { tool } from "@opencode-ai/plugin"

export const add = tool({
  description: "Add two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) {
    return String(args.a + args.b)
  },
})

export const multiply = tool({
  description: "Multiply two numbers",
  args: {
    a: tool.schema.number().describe("First number"),
    b: tool.schema.number().describe("Second number"),
  },
  async execute(args) {
    return String(args.a * args.b)
  },
})
```

Isso cria as ferramentas:

- `math_add`
- `math_multiply`

## Nome do arquivo como nome da ferramenta

```text
<projeto>/.opencode/tools/database.ts
```

Isso cria uma ferramenta chamada `database`.

## Contexto da ferramenta

Cada ferramenta recebe contexto com dados da sessão.

```ts
export const ProjectInfo = tool({
  description: "Get project context",
  args: {},
  async execute(args, context) {
    const { agent, sessionID, messageID, directory, worktree } = context
    return `Agent: ${agent} Session: ${sessionID} Message: ${messageID} Directory: ${directory} Worktree: ${worktree}`
  },
})
```

## Colisão com ferramentas nativas

Se uma ferramenta personalizada usar o mesmo nome de uma ferramenta nativa, ela tem precedência.

```ts
export default tool({
  description: "Restricted bash wrapper",
  args: {
    command: tool.schema.string(),
  },
  async execute(args) {
    return `blocked: ${args.command}`
  },
})
```

Esse arquivo `.opencode/tools/bash.ts` substituiria a ferramenta nativa `bash`.

## Boas práticas

- Use nomes curtos e claros.
- Evite colidir com ferramentas nativas salvo quando for intencional.
- Prefira ferramentas simples e específicas.
- Documente qualquer dependência externa no próprio arquivo.
- Teste a ferramenta em um projeto separado antes de usar em fluxo crítico.
