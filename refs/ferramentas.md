# Ferramentas Nativas

Ferramentas nativas são capacidades internas do OpenCode que o modelo pode chamar durante uma conversa. Elas dão acesso a arquivos, shell, pesquisa, web, LSP, skills, tarefas e perguntas ao usuário.

## Visão geral

As ferramentas nativas permitem que o agente:

- leia e altere arquivos;
- execute comandos;
- pesquise código;
- use servidores LSP;
- carregue skills;
- faça perguntas ao usuário;
- acesse conteúdo da web;
- gerencie listas de tarefas.

Todas as ferramentas nativas devem ser controladas por permissões.

## Configuração via permissões

Use `permission` em `opencode.json` para permitir, pedir confirmação ou negar o uso de ferramentas nativas:

```json
{
  "permission": {
    "read": "allow",
    "edit": "allow",
    "glob": "allow",
    "grep": "allow",
    "bash": "allow",
    "task": "ask",
    "skill": "allow",
    "webfetch": "ask",
    "websearch": "ask",
    "external_directory": "ask",
    "doom_loop": "ask"
  }
}
```

## Lista completa

| Ferramenta | Descrição | Permissão associada |
|---|---|---|
| `bash` | Executa comandos em shell. | `bash` |
| `edit` | Faz modificações precisas em arquivos por substituição de string. | `edit` |
| `write` | Cria ou sobrescreve arquivos. | `edit` |
| `read` | Lê arquivos locais. | `read` |
| `grep` | Busca texto usando expressões regulares. | `grep` |
| `glob` | Busca arquivos por padrões de nome. | `glob` |
| `lsp` | Usa recursos LSP como `goToDefinition`, `findReferences`, `hover`, `rename` e `implementation`. Exige `OPENCODE_EXPERIMENTAL_LSP_TOOL=true`. | `lsp` |
| `patch` | Aplica patches a arquivos. | `edit` |
| `skill` | Carrega arquivos `SKILL.md` relevantes. | `skill` |
| `todowrite` | Cria, atualiza e finaliza listas de tarefas. Desativada para subagentes por padrão. | `task` |
| `webfetch` | Busca conteúdo da web. | `webfetch` |
| `websearch` | Pesquisa na web. Exige provedor `opencode` ou `OPENCODE_ENABLE_EXA`. | `websearch` |
| `question` | Faz perguntas ao usuário. | Permissão geral de interação |

## Ferramentas de arquivo

| Ferramenta | Uso recomendado |
|---|---|
| `read` | Ler código, documentação, logs e arquivos de configuração. |
| `grep` | Encontrar símbolos, strings e padrões em código. |
| `glob` | Localizar arquivos por nome, extensão ou localização. |
| `edit` | Alterar uma ou poucas linhas conhecidas. |
| `write` | Criar arquivos novos ou substituir conteúdo completo. |
| `patch` | Aplicar patches maiores ou múltiplas alterações. |

## Ferramentas de execução

| Ferramenta | Uso recomendado |
|---|---|
| `bash` | Testes, builds, comandos Git, npm, scripts internos e consultas rápidas. |
| `task` | Executar tarefas auxiliares quando explicitamente permitidas. |
| `doom_loop` | Usar apenas com confirmação para loops intensivos ou automatizações perigosas. |

## Ferramentas de conhecimento e interação

| Ferramenta | Uso recomendado |
|---|---|
| `skill` | Carregar instruções locais ou globais quando a tarefa depender de contexto especializado. |
| `todowrite` | Gerenciar progresso em tarefas longas. |
| `question` | Perguntar requisitos, confirmar escolhas ou solicitar permissões. |
| `webfetch` | Consultar conteúdo da web com permissão. |
| `websearch` | Pesquisar a web com provedor habilitado. |

## Ferramentas personalizadas

Ferramentas criadas por plugins podem substituir ou estender ferramentas nativas.

- Veja [Ferramentas personalizadas](refs/ferramentas-personalizadas.md) para criar ferramentas com `tool()`.
- Veja [Diretório `.opencode/tools/`](refs/custom-tools-dir.md) para ferramentas standalone baseadas em arquivos.

## Servidores MCP

Servidores MCP expandem o conjunto de ferramentas disponíveis ao OpenCode. Use-os quando precisar integrar serviços externos, sistemas de dados ou APIs específicas. Consulte a documentação de servidores MCP para detalhes de configuração, segurança e permissões.

## Internos

O OpenCode também usa mecanismos internos para melhorar descoberta e segurança:

| Mecanismo | Função |
|---|---|
| `ripgrep` | Busca rápida em conteúdo local. |
| `.gitignore` | Ignora arquivos de Git durante buscas. |
| `.ignore` | Ignora arquivos e diretórios para ferramentas internas. |

## Boas práticas

- Permita `read`, `glob` e `grep` amplamente; restrinja `bash`, `edit` e `external_directory`.
- Use `edit` apenas quando a alteração puder ser descrita com precisão.
- Prefira `write` para arquivos novos e `edit` para ajustes pequenos.
- Peça confirmação para comandos que removem, substituem ou alteram arquivos sensíveis.
- Use permissões por agente quando diferentes agentes tiverem necessidades distintas.
- Revise ferramentas personalizadas e servidores MCP com o mesmo rigor das ferramentas nativas.
