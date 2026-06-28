# Compactação experimental de sessão

O hook experimental `experimental.session.compacting` permite customizar o contexto usado quando o OpenCode compacta uma sessão. Ele é executado antes da geração do prompt de continuação.

O hook recebe:

```ts
(input, output) => Promise<void>
```

| Campo | Tipo | Descrição |
|---|---|---|
| `input.sessionID` | `string` | ID da sessão que será compactada. |
| `output.context` | `string[]` | Trechos adicionais anexados ao prompt padrão. |
| `output.prompt` | `string` | Prompt completo; se definido, substitui o prompt padrão. |

## Injetar contexto adicional

Use `output.context.push()` para adicionar informações que devem sobreviver à compactação.

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const CompactionPlugin: Plugin = async (ctx) => {
  return {
    "experimental.session.compacting": async (input, output) => {
      output.context.push(`## Contexto do projeto
- Projeto: ${ctx.project.name ?? "sem nome"}
- Diretório atual: ${ctx.directory}
- Worktree: ${ctx.worktree}
- Mantenha foco nas mudanças já realizadas nesta sessão.`)

      output.context.push(
        `## Decisões importantes
- Prioridade atual: corrigir bugs antes de adicionar novas funcionalidades.
- Não apagar arquivos existentes sem confirmar a intenção do usuário.`,
      )
    },
  }
}
```

## Substituir o prompt inteiro

Se `output.prompt` for definido, o OpenCode ignora o prompt padrão e usa esse texto completo.

```ts
import type { Plugin } from "@opencode-ai/plugin"

export const CustomCompactionPlugin: Plugin = async () => {
  return {
    "experimental.session.compacting": async (input, output) => {
      output.prompt = `Você está gerando um prompt de continuação para uma sessão compactada.
Resuma:
1. O objetivo original da sessão
2. O que já foi implementado
3. Arquivos modificados e estado atual
4. Bloqueios, riscos e próximos passos

Formato esperado:
- Objetivo:
- Estado atual:
- Arquivos alterados:
- Próximo passo:
- Riscos:`
    },
  }
}
```

## Exemplo combinado

```ts
export const CompactionCompleta = async (ctx) => {
  return {
    "experimental.session.compacting": async (input, output) => {
      output.context.push(`## Estado atual
Sessão: ${input.sessionID}
Directory: ${ctx.directory}
Worktree: ${ctx.worktree}

Tarefas concluídas:
- Criar estrutura inicial do plugin
- Adicionar logging estruturado
- Configurar dependências externas`)

      output.prompt = `Continue a sessão preservando contexto técnico.

Instruções:
- Use o contexto adicional antes do resumo padrão.
- Preserve nomes de arquivos e caminhos relativos ao worktree.
- Não invente decisões que não aparecem no contexto fornecido.`
    },
  }
}
```

## Quando usar

- Para preservar domínio específico da aplicação.
- Para indicar arquivos críticos.
- Para registrar decisões de arquitetura.
- Para adaptar o resumo a fluxos multiagente ou multiagente.

## Cuidados

- Não inclua segredos ou dados sensíveis no prompt de compactação.
- Mantenha o texto curto e objetivo.
- Use `output.prompt` apenas quando o formato padrão for insuficiente.
- Teste o efeito da compactação em uma sessão real, pois ela altera a continuidade da conversa.
