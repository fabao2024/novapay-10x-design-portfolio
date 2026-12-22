# NovaPay em 10×: três opções

![As três opções lado a lado](../side-by-side.png)

| Opção | $/mês 1× | $/mês 10× | Dentro de $3.000 com 10×? | Maior risco |
|---|---|---|---|---|
| (a) Servidor antigo, maior | $85.07 | $824.32 | Sim | A rodada pode passar das 22:00: máquina maior não fica mais rápida. Com ~6 h em vez de 4, ~16.000 lojistas recebem atrasado, ~$6,7M por noite [1]. Se a máquina morrer, ninguém recebe: ~$20M parados por noite [2]. Pagamento em dobro já aconteceu: $1,990.03 em 7 noites [3]. |
| (b) Aposentar o servidor | $82.54 | $816.77 | Sim | A função nova paga em lotes de 1.000. Se um lote repetir ou falhar, ~1.000 lojistas recebem em dobro ou não recebem: ~$415.000 por lote [4]. |
| (c) (b) + Checkout em 2ª região | $90.43 | $895.63 | Sim | O mesmo da (b). E, num dia de região fora, os pagamentos e a contabilidade podem ficar diferentes: até ~$20M num dia para conferir à mão [5]. Custa +$78.86/mês [6]. |

Preços: `options/PRICES-1x-10x.md` l.70, l.96, l.126.

1. Prazo 18:00–22:00 (spec l.33-34); rodada de ~6 h (brief l.18; PRICES l.167-172): 2 h de 6 = 1/3 de 48.200 lojistas e de $20M (brief l.15-16).
2. $20M pagos por dia em 10× (brief l.15); "se ela morrer, ninguém recebe" (brief l.26).
3. `ARCHITECTURE.md` l.30 (R1).
4. $20M ÷ 48.200 ≈ $415 por lojista (brief l.15-16) × lote de 1.000 (PRICES l.30-31).
5. Só a tabela de pagamentos é copiada; a contabilidade fica em Ohio (PRICES l.174-177); 1 dia = ~$20M (brief l.15).
6. PRICES l.141.

## Recomendação
Opção **(b)**: aposentar o servidor. É a mais barata em 10×, cabe no prazo porque os lotes rodam em paralelo e acaba
a máquina da qual todo mundo depende. Detalhes em
[ADR-001](ADR-001-retire-payouts-server.md), status **proposed**.

## Do que a gente abre mão
- Sem segunda região para o Checkout: se us-east-2 cair, os lojistas param de receber pagamentos.
- Reescrever e testar o job de payouts como função em lotes.
- Sem servidor para "entrar e olhar": tudo por logs e métricas.
- Limite de 15 minutos por execução: lotes pequenos, cada um controlado.

A decisão é sua, Dana.
