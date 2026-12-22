# NovaPay at 10×: three options

![The three options side by side](../side-by-side.png)

| Option | $/month 1× | $/month 10× | Within $3,000 at 10×? | Biggest risk |
|---|---|---|---|---|
| (a) Legacy server, bigger | $85.07 | $824.32 | Yes | The run may go past 22:00: a bigger machine is not faster. At ~6 h instead of 4, ~16,000 merchants are paid late, ~$6.7M per night [1]. If the machine dies, nobody gets paid: ~$20M stuck per night [2]. Double payment has already happened: $1,990.03 over 7 nights [3]. |
| (b) Retire the server | $82.54 | $816.77 | Yes | The new function pays in batches of 1,000. If a batch repeats or fails, ~1,000 merchants are paid twice or not at all: ~$415,000 per batch [4]. |
| (c) (b) + Checkout in a 2nd region | $90.43 | $895.63 | Yes | Same as (b). And on a region outage, payments and accounting may diverge: up to ~$20M in one day to check by hand [5]. Costs +$78.86/month [6]. |

Prices: `options/PRICES-1x-10x.md` l.70, l.96, l.126.

1. Deadline 18:00–22:00 (spec l.33-34); ~6 h run (brief l.18; PRICES l.167-172): 2 h of 6 = 1/3 of 48,200 merchants and of $20M (brief l.15-16).
2. $20M paid per day at 10× (brief l.15); "if it dies, nobody gets paid" (brief l.26).
3. `ARCHITECTURE.md` l.30 (R1).
4. $20M ÷ 48,200 ≈ $415 per merchant (brief l.15-16) × batch of 1,000 (PRICES l.30-31).
5. Only the payments table is replicated; accounting stays in Ohio (PRICES l.174-177); 1 day = ~$20M (brief l.15).
6. PRICES l.141.

## Recommendation
Option **(b)**: retire the server. It is the cheapest at 10×, meets the deadline because batches run in parallel, and
removes the machine everyone depends on. Details in [ADR-001](ADR-001-retire-payouts-server.md), status **proposed**.

## What we give up
- No second region for Checkout: if us-east-2 goes down, merchants stop taking payments.
- Rewriting and testing the payouts job as a batched function.
- No server to "log in and look": everything through logs and metrics.
- 15-minute limit per execution: small batches, each one tracked.

The decision is yours, Dana.
