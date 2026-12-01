# alertas-rigoroso

Ponte entre o painel de estratégias e o monitor de alertas que roda na VM.

O arquivo `rigoroso.json` traz os jogos que passam no **filtro rigoroso** da estratégia
Pré-live (gol 30'–60'): cada time com 60%+ de jogos com gol na faixa, 7+ jogos no mando,
P hist. ≥ 60%, vantagem ≥ 5 p.p. sobre o mercado, EV ≥ +8% da stake, odd do lay aos 33'
entre 3,5 e 6,5 e temporada 25%+ disputada, só em jogos com Betfair.

- **Quem escreve:** uma tarefa agendada, às 07h50 e 14h50 (Brasília), logo depois que o
  painel recalcula a lista.
- **Quem lê:** o `monitor_ff.py` na VM, que avisa no Telegram 30 min antes de cada jogo.

Não há nenhuma credencial neste repositório. Só nome de jogo, horário e números do modelo.
