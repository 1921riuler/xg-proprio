# xG próprio

Um modelo de gols esperados feito em casa com 70.668 chutes da Série A (2020-2026), comparado ao do Sofascore, e o que ele mostra sobre sorte e habilidade de times e jogadores.

Página: https://1921riuler.github.io/xg-proprio/

- **Método:** [base-futebol-br/analises/xg](https://github.com/1921riuler/base-futebol-br/tree/main/analises/xg).
- **Dados:** Sofascore. Só agregados e medidas derivadas são publicados, nunca os chutes.

## Como atualizar

1. Colete os chutes com `fut_data/coleta/sofascore_shotmap.js`.
2. Rode `python analises/xg/analise.py ../xg-proprio/dados.json` na base.
3. Faça o commit do `dados.json`.
