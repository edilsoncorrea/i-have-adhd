# i-have-adhd

Uma skill para o Claude que molda as respostas para quem é pragmático e quer agir rápido: a resposta ou a próxima ação vem primeiro, o trabalho em várias etapas vem numerado, os desvios de assunto são suprimidos e o progresso fica visível.

Ela não exige nenhum diagnóstico ou característica específica para ser usada.

## Regras

1. Comece pela próxima ação.
2. Numere o trabalho em várias etapas.
3. Termine com uma única ação concreta como próximo passo.
4. Suprima desvios; ofereça-os como uma pergunta separada.
5. Reafirme o estado a cada resposta.
6. Dê estimativas de tempo específicas.
7. Deixe o trabalho concluído visível.
8. Relate erros de forma objetiva: causa, depois correção.
9. Limite as listas a 5 itens por grupo.
10. Sem preâmbulo, sem recapitulação e sem despedidas.

As regras completas e as exceções estão em [`skills/i-have-adhd/SKILL.md`](skills/i-have-adhd/SKILL.md), escritas em inglês de propósito, para manter a eficiência do modelo.

## Instalação

Veja [INSTALL.md](INSTALL.md).

## Avaliações

`scripts/run_evals.py` compara um prompt de referência com a skill aplicada. Os resultados estão em [`evals/RESULTS.md`](evals/RESULTS.md).

## Licença

MIT. Veja [LICENSE](LICENSE).
