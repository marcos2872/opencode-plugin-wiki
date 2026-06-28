# Carregamento de plugins

Plugins podem ser carregados por arquivos locais ou por pacotes npm. O OpenCode os carrega automaticamente em pontos específicos da inicialização.

## Locais

Coloque arquivos JavaScript ou TypeScript em:

- `.opencode/plugins/` — plugins do projeto.
- `~/.config/opencode/plugins/` — plugins globais.

Exemplo:

```text
<projeto>/.opencode/plugins/meu-plugin.js
```

## NPM

No `opencode.json`, adicione pacotes ao campo `plugin`.

```json
{
  "plugin": ["opencode-helicone-session", "opencode-wakatime", "@my-org/custom-plugin"]
}
```

Pacotes regulares e escopados são suportados.

## Ordem de carregamento

Os hooks são executados na seguinte ordem:

1. Config global (`~/.config/opencode/opencode.json`).
2. Config do projeto (`opencode.json`).
3. Plugin global (`~/.config/opencode/plugins/`).
4. Plugin local (`.opencode/plugins/`).

Pacotes npm com mesmo nome e versão são carregados uma única vez. Um plugin local e um pacote npm com nomes parecidos são carregados separadamente.

## Exemplo de estrutura

```text
<projeto>/
  opencode.json
  .opencode/
    plugins/
      meu-plugin.js
    tools/
      ferramenta.js
    package.json
```

`opencode.json`:

```json
{
  "plugin": ["@meu-org/plugin-publicado"],
  "permission": {
    "skill": {
      "*": "allow"
    }
  }
}
```

## Exemplo local

```js
// .opencode/plugins/meu-plugin.js
export const MeuPlugin = async ({ project, client, $, directory, worktree }) => {
  return {
    "session.idle": async ({ event }) => {
      await client.app.log({
        body: {
          service: "meu-plugin",
          level: "info",
          message: "Sessão ociosa",
          sessionID: event.properties.sessionID,
        },
      })
    },
  }
}
```

## Boas práticas

- Use plugins globais apenas para integrações compartilhadas.
- Use plugins locais para fluxos específicos de um projeto.
- Publique plugins NPM quando houver reuso entre múltiplos projetos.
- Documente a ordem de carregamento se o plugin depender de outro plugin.
