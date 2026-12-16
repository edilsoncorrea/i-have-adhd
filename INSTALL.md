# Instalação

## Claude Code, como plugin

Adicione este repositório como marketplace e instale o plugin:

```
/plugin marketplace add edilsoncorrea/i-have-adhd
/plugin install i-have-adhd@i-have-adhd
```

Ative por sessão com `/i-have-adhd`. A skill fica ativa até você dizer "stop adhd mode" ou "normal mode".

## Sempre ativa

Para aplicar as regras em todas as sessões, crie o arquivo de flag:

```bash
touch ~/.claude/.i-have-adhd-always
```

O hook de SessionStart (`hooks/always-on.sh` ou `hooks/always-on.mjs`) lê o arquivo e injeta o conjunto de regras. Apague o arquivo para desativar.

## Claude.ai ou outros apps de chat

Cole o conteúdo de `skills/i-have-adhd/SKILL.md` (sem o frontmatter) nas instruções do projeto ou no próprio chat.
