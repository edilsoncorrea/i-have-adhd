# pragmatic-mode

Uma skill para o Claude que molda as respostas para quem é pragmático e quer agir rápido. Cada resposta começa pela próxima ação e segue uma estrutura curta: o que é, para que serve, onde está o erro (quando houver), o ponto de atenção e o desfecho.

Ela não exige nenhum diagnóstico ou característica específica para ser usada.

## Formato da resposta

1. **O quê:** uma frase sobre a coisa ou a resposta.
2. **Propósito:** por que isso importa para o objetivo.
3. **Erro:** onde está, a causa e a correção. Só quando houver.
4. **Foco:** o ponto que mais merece atenção.
5. **Desfecho:** o que funciona agora ou o que falta, com uma próxima ação concreta.

As dez regras completas e as exceções estão em [`skills/pragmatic-mode/SKILL.md`](skills/pragmatic-mode/SKILL.md), escritas em inglês de propósito, para manter a eficiência do modelo.

## Instalação, desinstalação e uso

Veja [INSTALL.md](INSTALL.md), que cobre:
- instalar como plugin do Claude Code;
- desinstalar;
- desligar temporariamente e religar;
- manter o modo sempre ativo.

## Instalação sem o Marketplace (arquivos locais do Git)

Use esta forma se quiser instalar direto da pasta clonada, sem passar pelo marketplace do GitHub.

1. Clone o branch:
   ```bash
   git clone -b pragmatico https://github.com/edilsoncorrea/i-have-adhd ~/pragmatic-mode
   ```
2. Escolha uma destas formas:
   - **Só nesta sessão:** `claude --plugin-dir ~/pragmatic-mode`. Ao fechar o Claude Code, o plugin deixa de estar ativo.
   - **Instalação permanente:** trate a pasta como marketplace local:
     ```
     /plugin marketplace add ~/pragmatic-mode
     /plugin install pragmatic-mode@pragmatic-mode
     ```
3. Para atualizar, rode `git -C ~/pragmatic-mode pull` e reinicie o Claude Code.
4. Para desinstalar, remova o plugin com `/plugin` e apague a pasta com `rm -rf ~/pragmatic-mode`.

Os comandos `--plugin-dir` e `marketplace add` com caminho local não foram testados nesta sessão. Confirme na sua versão do Claude Code.

## Coexistência com a versão anterior

O plugin se chama `pragmatic-mode`, diferente de `i-have-adhd`. As duas versões podem ser instaladas ao mesmo tempo, sem conflito de nome.

## Avaliações

`scripts/run_evals.py` compara um prompt de referência com a skill aplicada. Os resultados atuais em [`evals/RESULTS.md`](evals/RESULTS.md) foram medidos com a versão anterior, e não valem para esta.

## Licença

MIT. Veja [LICENSE](LICENSE). Baseado no trabalho original de Ayoub G. (ayghri/i-have-adhd).
