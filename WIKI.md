# Wiki de Desenvolvimento de Plugins para OpenCode

## Visão geral

Plugins do OpenCode são módulos JavaScript ou TypeScript que estendem o comportamento do cliente, do servidor e das ferramentas disponíveis durante uma sessão. Eles permitem interceptar eventos, adicionar ferramentas personalizadas, injetar variáveis de ambiente, proteger arquivos, enviar notificações, integrar serviços externos e customizar fluxos internos como compactação de sessão.

Um plugin é carregado como um módulo que exporta uma função assíncrona. Essa função recebe um contexto com o cliente OpenCode, o projeto atual, o diretório de trabalho, o worktree, o shell API `$` e informações adicionais. A função deve retornar um objeto de hooks.

```js
export const MeuPlugin = async ({ project, client, $, directory, worktree }) => {
  return {
    // Hooks de comportamento aqui
  }
}
```

## Fluxo comum de desenvolvimento

```mermaid
flowchart TD
    A[Colocar plugin em .opencode/plugins/ ou ~/.config/opencode/plugins/] --> B[OpenCode carrega no inicialização]
    C[Adicionar pacote.json em .opencode/ se precisar de dependências] --> B
    B --> D[Plugin exporta função assíncrona]
    D --> E[OpenCode chama a função com project, client, $, directory, worktree]
    E --> F[Plugin retorna hooks]
    F --> G[Hooks são disparados durante sessões, ferramentas, eventos e TUI]
```

## Índice de funcionalidades

| Funcionalidade | Descrição | Referência |
|---|---|---|
| Agentes Customizados | Perfis de comportamento para agentes primários, subagentes e sobreposições de agentes integrados. | [agentes-customizados.md](refs/agentes-customizados.md) |
| Estrutura básica | Modelo mínimo de plugin, contexto recebido e objeto de hooks retornado. | [estrutura-basica.md](refs/estrutura-basica.md) |
| Eventos | Lista completa de eventos suportados, payloads esperados e exemplos de assinatura. | [eventos.md](refs/eventos.md) |
| Carregamento | Locais, formato npm, ordem de carregamento e diferenças entre plugins locais e pacotes. | [carregamento.md](refs/carregamento.md) |
| Comandos Personalizados | Atalhos `/comando` no TUI que disparam prompts predefinidos. | [comandos.md](refs/comandos.md) |
| Diretório `.opencode/tools/` | Criação de ferramentas standalone com nome baseado no arquivo, múltiplos exports e contexto de sessão. | [custom-tools-dir.md](refs/custom-tools-dir.md) |
| Compactação de sessão | Hook experimental para injetar contexto durante a compactação e substituir o prompt completo. | [compaction.md](refs/compaction.md) |
| Dependências externas | Instalação de pacotes npm para plugins locais e ferramentas do diretório `.opencode/tools/`. | [dependencias.md](refs/dependencias.md) |
| Ferramentas Nativas | Lista de ferramentas internas do OpenCode, permissões e ferramentas auxiliares. | [ferramentas.md](refs/ferramentas.md) |
| Ferramentas personalizadas | Criação de ferramentas customizadas com a helper `tool()` e substituição de ferramentas nativas. | [ferramentas-personalizadas.md](refs/ferramentas-personalizadas.md) |
| Injeção de ambiente | Uso do hook `shell.env` para injetar variáveis em todos os shells. | [injetar-env.md](refs/injetar-env.md) |
| API HTTP do servidor | Uso de `opencode serve`, endpoints, autenticação e OpenAPI em `/doc`. | [server-api.md](refs/server-api.md) |
| Logging estruturado | Registro de logs via `client.app.log()` com níveis `debug`, `info`, `warn` e `error`. | [logging.md](refs/logging.md) |
| Notificações | Envio de alertas do sistema usando eventos e o shell API `$` do Bun. | [notificacoes.md](refs/notificacoes.md) |
| Permissões | Controle de ações `allow`, `ask` e `deny` para ferramentas nativas e agentes. | [permissoes.md](refs/permissoes.md) |
| Proteção de arquivos | Bloqueio de leitura ou execução de arquivos sensíveis com `tool.execute.before`. | [protecao-arquivos.md](refs/protecao-arquivos.md) |
| SDK OpenCode | Clientes `createOpencode()` e `createOpencodeClient()`, APIs completas e saída estruturada. | [sdk.md](refs/sdk.md) |
| Skills de agentes | Definição de `SKILL.md`, descoberta, permissões, overrides por agente e troubleshooting. | [skills.md](refs/skills.md) |
| TypeScript | Tipagem com `Plugin` de `@opencode-ai/plugin` e ferramentas tipadas com Zod. | [typescript.md](refs/typescript.md) |

## Organização recomendada

```text
<projeto>/
  .opencode/
    plugins/
      meu-plugin.js
    tools/
      ferramenta.js
    package.json
    skills/
      guia-projeto/
        SKILL.md
```

Para plugins globais, copie a mesma estrutura para `~/.config/opencode/`.

## Boas práticas

- Prefira hooks pequenos e específicos; evite plugins que fazem muitas coisas diferentes.
- Use `client.app.log()` para registrar eventos observáveis.
- Evite armazenar segredos no código do plugin; injete variáveis sensíveis pelo ambiente ou pelo próprio OpenCode.
- Trate erros dentro dos hooks para evitar falhas silenciosas em sessões longas.
- Use TypeScript quando precisar de validação forte, especialmente para ferramentas customizadas.
- Teste hooks que alteram ferramentas ou ambiente em um projeto separado antes de usar em trabalho crítico.
