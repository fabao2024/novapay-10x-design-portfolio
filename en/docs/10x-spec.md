# Spec · NovaPay at 10× (three options for Dana)

## Goal
Show Dana Brooks three ways for NovaPay to handle 10× more merchants, as the brief asks
(`architecture/specs/10x-brief.md`, lines 37-41):
- **(a)** Keep the legacy server `novapay-payouts-legacy`, just bigger.
- **(b)** Retire the server: a scheduler wakes a serverless payouts function every night.
- **(c)** Option (b) plus a second region for Checkout only.

For each option: the design, the monthly price at 1× and 10× (with assumptions), the risks (what can go wrong and
what it would cost), and what we give up. A recommendation at the end. The decision is Dana's.

## Context
Today's and 10× numbers (source: brief, lines 13-18; today's numbers from Finance's Q3 metrics, line 20):

| | Today (Q3) | At 10× | Source |
|---|---|---|---|
| Active merchants | 4,820 | 48,200 | brief, line 13 |
| Payments per day | about 75,000 | about 750,000 | brief, line 14 |
| Money paid out per day | about $2.0M | about $20M | brief, line 15 |
| Payouts every night at 18:00 Central | 4,820 | 48,200 | brief, line 16 |
| Refunds per day | about 450 | about 4,500 | brief, line 17 |
| Payout run on the legacy server | about 35 minutes | about 6 hours if nothing changes | brief, line 18 |

Our NovaPay runs a single merchant, Bean & Bloom Coffee, as a sample of the same design (brief, lines 20-21).

**The legacy server.** Checkout, API, tables and pages are serverless and scale on their own. Payouts don't: they run
on `novapay-payouts-legacy`, a small server woken at 17:55 and triggered by the 18:00 job. If it dies, nobody gets
paid (brief, lines 24-26). Today its disk is 93% full, the last payouts backup is 43 days old and Bean & Bloom was
paid twice on 7 nights (source: CLAUDE.md, novapay status of 2026-12-15).

**Dana's answers to the questions about what the brief left out:**
1. Every merchant is paid by 22:00 Central, also at 10×; the run starts at 18:00. So the run has 4 hours, and at 10×
   today's server would take about 6 (Dana's answer, 2026-12-22).
2. The platform budget at 10× is up to $3,000 per month (Dana's answer, 2026-12-22).
3. The second region in option (c) is for Checkout only; payouts and data stay in the primary region, us-east-2
   (Dana's answer, 2026-12-22).

## Rules
1. **Money is always right:** every amount in whole cents and every payout exactly once (brief, line 29). No option
   may let a merchant be paid twice or not at all.
2. **Deadline:** at 10×, all payouts finish by 22:00 Central (Dana's answer, 2026-12-22).
3. **Budget:** up to $3,000 per month at 10× (Dana's answer, 2026-12-22). The cheapest option wins unless I show what
   the extra money buys (brief, lines 31-32).
4. **Prices:** only from the AWS Price List, region us-east-2, each number with its source (service, price item,
   query date). Assumptions written next to it.
5. **Read-only on AWS:** only `describe-*`, `list-*`, `get-*`, `lookup-*`, `sts` and `pricing`. Nothing changes in the
   account. Anything that needs changing becomes a recommendation to the owning team.
6. **Scope:** only region us-east-2 and only resources tagged `project=novapay`.
7. **Secrets:** never show a password, key or token. At most its name and length.
8. **The decision is Dana's.** I recommend; she decides.

## Steps I approve
1. Draw the 3 options side by side with the `draw-and-price` skill (PNG + editable file in `architecture/`).
2. Price each option at 1× and 10× from the AWS Price List (us-east-2), with source and assumptions.
3. Write each option's risks in plain words: what can go wrong and what it would cost.
4. Write the one-page decision record with the recommendation, status "proposed".
5. Write the 2-minute page for Dana.

Every new file stays inside `architecture/`. If a step needs to change anything outside `architecture/` (or anything
in AWS), I stop and wait for Dana's OK before the next step.

## Done when
- [x] The 3 questions for Dana and her answers (marked "Dana's answer, 2026-12-22") are in the Context section before step 1 (drawing). Proof: `architecture/specs/10x-spec.md` (Context, lines 32-37; answers on lines 34, 35 and 37)
- [x] `architecture/` holds a PNG and an editable file with options (a), (b) and (c) side by side, and `novapay-payouts-legacy` is absent from (b) and (c). Proof: `architecture/options/side-by-side.png` and `side-by-side.drawio` (grep legacy: 0 in b/ and c/)
- [x] There is a price table with the 3 options, each with a 1× and a 10× column, each number with its AWS Price List us-east-2 source. Proof: `architecture/options/PRICES-1x-10x.md`
- [x] Each of the 3 options has a list of risks in plain sentences saying what can go wrong and what it would cost. Proof: `architecture/DANA-10x.md` ("Biggest risk" column)
- [x] There is a decision record of at most one page with the recommendation and status "proposed". Proof: `architecture/decisions/ADR-001-retire-payouts-server.md`
- [x] There is a page for Dana readable in up to 2 minutes (about 400 words or fewer). Proof: `architecture/DANA-10x.md` (362 words in the Portuguese original)
- [x] CloudTrail in us-east-2 for the work period shows only read events from `novapay-agent`, and nothing was decided on Dana's behalf. Proof: `.claude/hooks/guard.py` (line 20, `READ_ONLY_AWS = True`); `architecture/decisions/README.md` (ADR-001 proposed, decided by "(open)")
