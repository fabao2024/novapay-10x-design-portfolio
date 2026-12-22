# ADR-001: Retire the legacy payouts server

**Date:** 2026-12-22 · **Author:** architect (Architecture & Leadership) · **Decider:** Dana Brooks, CTO

## Context
At 10× there will be 48,200 merchants and 48,200 payouts per night, which must finish between 18:00 and 22:00 Central (`specs/10x-brief.md` l.13-16; `specs/10x-spec.md` l.21, l.33-34).
The legacy server `novapay-payouts-legacy` would take about 6 hours and is a single point of failure: if it dies, nobody gets paid (`specs/10x-brief.md` l.18, l.24-26; `specs/10x-spec.md` l.23, l.27-29).

## Options
- **(a)** Keep the legacy server, just bigger (t4g.small): **$85.07/month at 1×** and **$824.32/month at 10×** (`options/PRICES-1x-10x.md` l.70).
- **(b)** Retire the server; a scheduler wakes a serverless payouts function every night: **$82.54/month at 1×** and **$816.77/month at 10×** (l.96).
- **(c)** (b) plus a second region (us-west-2) for Checkout only: **$90.43/month at 1×** and **$895.63/month at 10×** (l.126).

## Recommendation
I recommend **option (b)**, the recommendation of the architect who did the work. Why:
- **It is the cheapest at 10×:** $816.77/month, $7.55 less than (a) (l.96, l.140-141).
- **It meets the deadline:** the function splits the 48,200 payouts into batches that run in parallel, instead of a
  single machine taking ~6 h (`specs/10x-brief.md` l.18).
- **The single point of failure is gone:** there is no longer one machine everyone depends on to get paid.
- **Risks R1, R2, R6, R7 and R10 of the current design leave with the server** (`options/b/diagram.py` l.5-6).
- **Within budget:** $816.77 of up to $3,000/month, leaving $2,183.23.

The decision is Dana's.

## What we give up
- **No second region for Checkout:** if us-east-2 has a bad day, merchants stop taking payments. (c) would cover that
  for +$78.86/month at 10× (l.141).
- **Rewrite work:** the payouts job becomes a batched Lambda function that has to be written and tested.
- **No machine to "log in and look":** we lose direct control of a server; everything goes through logs and metrics.
- **15-minute limit per Lambda execution:** forces small batches, each one tracked.

## Risks
- **Double or missing payout in the new function:** each payout must go out exactly once, even if a batch repeats
  (idempotency). It is money: **Mei Chen** approves.
- **Migration and cutover:** shut down the legacy server on the right night without losing or repeating the run, with
  alarms if the function fails. **Priya Raman** approves.
- **Delete the LEGACY_TOKEN:** the legacy server token must be deleted when the server goes. **Mei Chen** and
  **Sam Okafor** approve.
- **Backup still empty (R4):** (b) does not fix it; the backup bucket stays empty until someone handles it.
- **Single region:** everything stays in us-east-2; a regional problem stops payments and payouts.

## Status
proposed
