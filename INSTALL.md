# Instalação

Este guia cobre o plugin `pragmatic-mode` no Claude Code.

## Instalar

Adicione o marketplace deste repositório e instale o plugin:

```
/plugin marketplace add edilsoncorrea/i-have-adhd
/plugin install pragmatic-mode@pragmatic-mode
```

Antes do merge na `main`, o marketplace precisa apontar para o branch `pragmatico`. Não verifiquei a sintaxe exata para escolher um branch no `/plugin marketplace add`. Confira no próprio Claude Code, ou faça o merge primeiro.

## Instalação sem o Marketplace (arquivos locais do Git)

Clone o branch e aponte o Claude Code para a pasta:

```bash
git clone -b pragmatico https://github.com/edilsoncorrea/i-have-adhd ~/pragmatic-mode
claude --plugin-dir ~/pragmatic-mode
```

Para instalar de forma permanente a partir da pasta local, use `/plugin marketplace add ~/pragmatic-mode` e depois `/plugin install pragmatic-mode@pragmatic-mode`. Atualize com `git -C ~/pragmatic-mode pull`.

Esses comandos não foram testados nesta sessão. Confirme na sua versão do Claude Code.

## Usar por sessão

- Ligar: `/pragmatic-mode`.
- Desligar nesta sessão: diga "stop pragmatic mode" ou "modo pragmático off".
- Ligar de novo: `/pragmatic-mode`.

## Sempre ativo

Para aplicar o modo em todas as sessões, crie o arquivo de flag:

```bash
touch ~/.claude/.pragmatic-mode-always
```

O hook de SessionStart (`hooks/always-on.sh` ou `hooks/always-on.mjs`) lê o arquivo e injeta as regras no início de cada sessão.

- **Desligar temporariamente:** renomeie o arquivo, por exemplo `mv ~/.claude/.pragmatic-mode-always ~/.claude/.pragmatic-mode-always.off`.
- **Religar:** renomeie de volta.
- **Desligar de vez:** apague o arquivo com `rm ~/.claude/.pragmatic-mode-always`.

## Desinstalar

Remova o plugin pelo gerenciador do Claude Code, com `/plugin`. Não verifiquei o comando exato nesta sessão. Depois, apague o arquivo de flag, se ele existir.

## Claude.ai ou outros apps de chat

Cole o conteúdo de `skills/pragmatic-mode/SKILL.md` (sem o frontmatter) nas instruções do projeto ou no próprio chat.
