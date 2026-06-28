# Comandos Personalizados

Comandos personalizados são atalhos `/comando` no TUI que disparam prompts predefinidos. Eles permitem padronizar rotinas como testes, criação de arquivos, análise de cobertura, revisão de mudanças e revisão de componentes.

## Estrutura de arquivos

Crie arquivos `.md` em:

- `.opencode/commands/` para comandos do projeto.
- `~/.config/opencode/commands/` para comandos globais.

O nome do arquivo define o comando. Por exemplo, `test.md` cria `/test`.

```text
<projeto>/.opencode/commands/test.md
```

## Configuração global via JSON

Comandos integrados e sobreposições podem ser configurados no campo `command` de `opencode.json`:

```json
{
  "command": {
    "test": {
      "description": "Executa os testes do projeto",
      "agent": "build",
      "subtask": false,
      "template": "Execute os testes do projeto.\n!`npm test $ARGUMENTS`"
    }
  }
}
```

## Opções

| Opção | Obrigatório | Descrição |
|---|---|---|
| `template` | Sim | Prompt usado quando o comando é invocado. |
| `description` | Não | Texto curto usado em menus e sugestões. |
| `agent` | Não | Agente usado para executar o comando. |
| `subtask` | Não | Quando `true`, o comando é tratado como subtarefa. |
| `model` | Não | Modelo específico para o comando. |

## placeholders

| Placeholder | Uso |
|---|---|
| `$ARGUMENTS` | Argumentos digitados após o comando. |
| `$1` | Primeiro argumento separado por espaço. |
| `$2` | Segundo argumento separado por espaço. |
| `$3` | Terceiro argumento separado por espaço. |
| `$4` | Quarto argumento separado por espaço. |
| `$5` | Quinto argumento separado por espaço. |

## Shell output injection

Use `!`comando bash`` para injetar a saída de um comando bash no prompt:

```text
!`npm test $ARGUMENTS`
```

Exemplo:

```text
Analise a saída dos testes:
!`npm test $ARGUMENTS`
```

## Referências de arquivos

Use `@caminho/do/arquivo` para referenciar arquivos no prompt:

```text
Leia o componente em @src/component/Button.tsx.
```

O OpenCode pode incluir contexto do arquivo referenciado no fluxo do comando.

## Comandos integrados

| Comando | Descrição |
|---|---|
| `/init` | Inicializa um novo projeto ou fluxo. |
| `/undo` | Reverte a última mudança relevante. |
| `/redo` | Repete uma mudança revertida. |
| `/share` | Compartilha contexto ou resultado da sessão. |
| `/help` | Exibe ajuda. |

## Substituir comandos integrados

Defina o mesmo nome em `opencode.json` ou em `.opencode/commands/` para substituir um comando integrado:

```json
{
  "command": {
    "help": {
      "description": "Ajuda específica do projeto",
      "template": "Use este guia do projeto: https://docs.example.com/help"
    }
  }
}
```

Prefira substituir `/help` apenas quando o projeto tiver documentação própria ou fluxo específico.

## Exemplo Markdown

```markdown
# /test

description: Executa os testes do projeto.
agent: build
subtask: false
template: |
  Execute os testes do projeto com os argumentos fornecidos.

  !`npm test $ARGUMENTS`

  Resuma falhas, arquivos afetados e próximas ações recomendadas.
```

## Exemplo completo: `/test`

```markdown
# /test

description: Executa os testes do projeto.
agent: build
subtask: false
model: modelo-padrao
template: |
  Execute os testes do projeto com os argumentos informados.

  !`npm test $ARGUMENTS`

  Depois, explique:
  - quais testes falharam;
  - arquivos afetados;
  - provável causa;
  - próximas ações.
```

## Exemplo completo: `/component`

```markdown
# /component

description: Cria ou ajusta um componente de interface.
agent: build
subtask: true
template: |
  Crie um componente de interface reutilizável.

  Nome do componente: $1
  Pasta alvo: $2
  Funcionalidade:
  $ARGUMENTS

  Antes de editar, identifique padrões existentes em componentes parecidos.
  Se $2 estiver vazio, escolha uma pasta adequada no projeto.
```

## Exemplo completo: `/create-file`

```markdown
# /create-file

description: Cria um arquivo com conteúdo a partir do prompt.
agent: general
subtask: true
template: |
  Crie um arquivo no caminho informado.

  Caminho: $1
  Conteúdo:
  $ARGUMENTS

  Se $1 estiver vazio, pergunte antes de criar o arquivo.
```

## Exemplo completo: `/analyze-coverage`

```markdown
# /analyze-coverage

description: Analisa relatório de cobertura de testes.
agent: build
subtask: true
template: |
  Analise a cobertura de testes do projeto.

  !`npm run coverage:report`

  Depois, informe:
  - cobertura geral;
  - arquivos com maior queda;
  - lacunas críticas;
  - sugestões de testes.
```

## Exemplo completo: `/review-changes`

```markdown
# /review-changes

description: Revisa mudanças locais e propostas de commit.
agent: review
subtask: true
template: |
  Revise as mudanças locais e sugira melhorias antes do commit.

  !`git diff --stat`
  !`git diff --unified=3`

  Foque em:
  - risco de regressão;
  - clareza de nomes;
  - tratamento de erros;
  - testes necessários;
  - mensagens de commit.
```

## Exemplo completo: `/review-component`

```markdown
# /review-component

description: Revisa um componente de interface específico.
agent: review
subtask: true
template: |
  Revise o componente em @src/component/$1.

  Avalie:
  - responsabilidade única;
  - acessibilidade;
  - reutilização;
  - nomes de props;
  - estados de carregamento, erro e vazio;
  - testes necessários.

  Se o componente usar $2 como argumento, considere esse nome no contexto da revisão.
```

## Boas práticas

- Mantenha comandos curtos e com objetivo único.
- Descreva claramente quando usar cada comando.
- Use placeholders apenas quando a entrada do usuário for previsível.
- Use `agent` para rotear comandos para especialistas.
- Use `subtask: true` para comandos que executam uma operação específica e não uma conversa aberta.
- Evite comandos que executam alterações sem confirmação explícita.
