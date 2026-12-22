🇧🇷 [Português](../README.md) · 🇺🇸 **English**

# NovaPay — Three Architectures to Scale 10× and an AWS Cost Model, Driven with AI Agents

![cover](capa.png)

**Role:** Cloud Architect

A hands-on project based on a real fintech scenario: three architecture options for a payments platform, deployed in
my own AWS account, to grow tenfold, designed and priced by directing a team of AI agents (Claude Code).

| (a) Keep the legacy server, bigger | (b) Retire it: serverless payouts | (c) (b) + a second region |
|---|---|---|
| ![a](design-a.png) | ![b](design-b.png) | ![c](design-c.png) |

## The problem
The CTO (the stakeholder in this scenario) expected ten times more merchants and asked for priced options in a
one-page brief. Every payout to merchants depended on a single legacy server: the serverless core scales on its own,
that server does not.

## What I did
- Turned the CTO's brief into a spec in the repository, had the agent return the open questions, and wrote "done when"
  checks I could verify.
- Made "read the brief first" a team rule in `CLAUDE.md`.
- Directed the `cloud-architect` agent to design and draw three options as code, side by side, read-only.
- Directed the `cost-analyst` agent to price each option at today's size and at 10× with the AWS Price List, every unit
  price with its source and every assumption written down; I questioned a number and checked it myself.
- Wrote a decision record (ADR, status "proposed") and a one-page recommendation for the CTO.
- Turned the procedure into a reusable skill, `/design-option`, and proved it repeats on a fourth option.

## Results
| Option | $/month at 1× | $/month at 10× | What it gives up |
|---|---|---|---|
| (a) Keep the legacy server, bigger | $85.07 | $824.32 | Still a single point of failure, and the run may not finish by 22:00 |
| (b) Retire it: serverless payouts | $82.54 | $816.77 | No second region; the payouts job must be rewritten in batches and tested |
| (c) (b) + a second region | $90.43 | $895.63 | More cost and complexity; the ledger is not replicated to the second region |

Full-price estimates from the AWS Price List (us-east-2; second region in us-west-2), based on the assumptions in
[PRICES-1x-10x.md](docs/PRICES-1x-10x.md). Not actual spend. Scenario budget at 10×: $3,000/month.

![cost chart](cost-chart.png)

- **Recommendation:** retire the legacy server (option b), recorded in an [ADR](docs/ADR-001-retire-payouts-server.md)
  with what we give up; the decision stays with the CTO.
- **A reusable skill:** [`/design-option`](docs/design-option-SKILL.md) designs, draws, prices at 1× and 10× and adds
  a new option to the decision record, the same way every time. On the fourth option, (d), the whole platform in two
  regions, it came to $112.43 at 1× and $1,112.10 at 10× ([details](docs/PRICES-d.md), [design](design-d.png)).

## Evidence
| What it shows | Document |
|---|---|
| The spec and the "done when" checks | [10x-spec.md](docs/10x-spec.md) |
| The three designs side by side | [side-by-side.png](side-by-side.png) |
| The price table at 1× and 10× | [PRICES-1x-10x.md](docs/PRICES-1x-10x.md) |
| The decision record | [ADR-001](docs/ADR-001-retire-payouts-server.md) · [decision list](docs/decisions.md) |
| The one-pager for the CTO | [DANA-10x.md](docs/DANA-10x.md) |
| The skill | [design-option-SKILL.md](docs/design-option-SKILL.md) |

## How it works
![solution architecture](arquitetura.png)

1. The CTO's brief lives in the repository as a spec, with "done when" checks.
2. The agents read the brief first (a rule in `CLAUDE.md`), then design, draw and price, read-only.
3. I review each plan, question the numbers and approve.
4. The decision record and the one-pager go to the CTO; the procedure is saved as a skill.

## What I learned
- A written brief becomes yes/no checks, and asking what is missing (the 22:00 deadline and the budget) changes the design.
- Pricing at 1× and 10× shows where the money is: payment traffic is almost all of it, so choosing between options is
  more about risk and deadline than cost.
- Turning the procedure into a skill makes the next option come out in the same format, with assumptions approved before price.

## Technologies
AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudFront, EC2, Price List) · Python `diagrams` ·
Claude Code skills · AI agents · Git/GitHub

---
Fabio Pettian · [LinkedIn](https://www.linkedin.com/in/fabiopettian-ai)

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
