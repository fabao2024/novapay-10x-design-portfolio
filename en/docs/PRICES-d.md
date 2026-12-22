# What option (d) costs at 1× and 10×

**Date:** 2026-12-22 · **Region:** us-east-2 (US East (Ohio)) for everything that already exists; us-west-2 (US West
(Oregon)) only for the second-region pieces · **For:** Dana Brooks, CTO, and Rachel Kim, CFO · **Author:** cost-analyst
(Architecture & Leadership)

**Option (d):** (c) plus all of NovaPay in the second region (us-west-2), payouts included, on standby (design:
`architecture/options/d/diagram.py`). Dana's answer 3 ("second region for Checkout only") applies to (c), not to (d).

**Full price, no free tier and no credits.** Prices from the **AWS Price List** (read-only), queried on 2026-12-22.
Lines that already existed come from the (c) table in `PRICES-1x-10x.md`, with the line cited.

**Assumptions (approved by the user, 2026-12-22):**
- **1×:** 4,820 merchants, 75,000 payments/day, 4,820 payouts/night, 450 refunds/day. **10×:** all × 10. Month =
  30 days; fixed pieces = 730 h. Deadline 22:00 Central; budget up to $3,000/month at 10×. No server.
- **Base:** all of (c) in us-east-2, same assumptions and prices. **No double counting:** the 4 west lines (c) already
  had are removed and replaced by the (d) lines, which cover all 4 tables. Without them the base is exactly the total
  of (b): $82.54 (1×) and $816.77 (10×).
- **us-west-2 on standby (0% of traffic):** API Gateway, both Lambdas, west CloudFront and EventBridge at $0/month.
  The west payouts scheduler is **off**. A failover day is in note 1 (not added).
- **4 global tables:** 1 replicated write in us-west-2 per write in us-east-2: **4,816,200** at 1× and **48,162,000**
  at 10×. ~1 KB cross-region transfer per replicated write. Replica storage: same as primary (55.12 GB at 1×,
  551.17 GB at 10×).
- **S3 (replicated receipts):** 1 replicated PUT per receipt; ~1 KB transfer each; replica storage ~2.2 KB per
  receipt × 12 months. Replicated pages bucket: ~$0.
- **New alarms:** 4 replication lag alarms (one per table), in us-east-2.
- Units: GB = 2^30 bytes, KB = 1,024 bytes. Each line rounded to the cent (POLICY.md section 4).
- Everything is an **estimate**, not real spend.

## Option (d): (c) + all of NovaPay in us-west-2, payouts included (standby)

| Piece | Unit price | Source (service code and filter, SKU) | Qty 1× | Qty 10× | $/month 1× | $/month 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute, 256 MB arm64), Ohio | $0.0000133334 per GB-s | AWSLambda · usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA (PRICES-1x-10x.md l.102) | 1,833,435 GB-s | 18,334,350 GB-s | $24.45 | $244.46 |
| CloudFront (data out to the internet) | $0.085 per GB (first 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF (l.103) | 214.58 GB | 2,145,77 GB | $18.24 | $182.39 |
| DynamoDB (storage, 12 months), Ohio | $0.25 per GB-month | AmazonDynamoDB · usagetype=USE2-TimedStorage-ByteHrs (paid tier) · SKU GAHPNMT39TQ47AGG (l.104) | 55.12 GB | 551.17 GB | $13.78 | $137.79 |
| **Replicas of the 4 tables in us-west-2 (storage, 12 months)** | $0.25 per GB-month | AmazonDynamoDB · usagetype=USW2-TimedStorage-ByteHrs (paid tier, above 25 GB) · SKU UNCJFSHZ2ZQGDPJV | 55.12 GB (4,816,200 × 12 × 1 KB) | 551.17 GB (48,162,000 × 12 × 1 KB) | $13.78 | $137.79 |
| S3 (receipt PUTs), Ohio | $0.005 per 1.000 PUT | AmazonS3 · usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 (l.105) | 2,250,000 | 22,500,000 | $11.25 | $112.50 |
| **S3: replicated receipt PUTs in us-west-2** | $0.005 per 1.000 PUT | AmazonS3 · usagetype=USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6 | 2,250,000 | 22,500,000 | $11.25 | $112.50 |
| CloudFront (HTTPS requests) | $0.0100 per 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J (l.107) | 4,500,000 | 45,000,000 | $4.50 | $45.00 |
| DynamoDB (on-demand writes), Ohio | $0.625 per million WRU | AmazonDynamoDB · usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 (l.108) | 4,816,200 | 48,162,000 | $3.01 | $30.10 |
| **Replicated writes in us-west-2 (4 tables)** | $0.625 per million rWRU | AmazonDynamoDB · usagetype=USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 4,816,200 | 48,162,000 | $3.01 | $30.10 |
| API Gateway HTTP (requests), Ohio | $1.00 per million (first 300 M) | AmazonApiGateway · usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB (l.109) | 2,263,500 | 22,635,000 | $2.26 | $22.64 |
| EventBridge (events), Ohio | $1.00 per million | AWSEvents · usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z (l.110) | 2,250,000 | 22,500,000 | $2.25 | $22.50 |
| **S3: storage of the receipts replica in us-west-2 (12 months)** | $0.023 per GB-month (first 50 TB) | AmazonS3 · usagetype=USW2-TimedStorage-ByteHrs · SKU Z3FQZG73HYSPVABR | 57.35 GB (2,250,000 × 12 × ~2.2 KB) | 573.48 GB | $1.32 | $13.19 |
| CloudWatch Logs (ingestion), Ohio | $0.50 per GB | AmazonCloudWatch · usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 (l.112) | 1.37 GB | 13.70 GB | $0.69 | $6.85 |
| Lambda `api` (invocations), Ohio | $0.20 per million | AWSLambda · usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.113) | 2,263,500 | 22,635,000 | $0.45 | $4.53 |
| Payouts Lambda (compute, 512 MB arm64), Ohio | $0.0000133334 per GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA (l.114) | 31,812 GB-s | 318,120 GB-s | $0.42 | $4.24 |
| DynamoDB (payout reads), Ohio | $0.125 per million RRU | AmazonDynamoDB · usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE (l.115) | 2,250,000 | 22,500,000 | $0.28 | $2.81 |
| **Transfer Ohio → Oregon (replication of the 4 tables)** | $0.02 per GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 4.59 GB (4,816,200 × 1 KB) | 45.93 GB | $0.09 | $0.92 |
| **Transfer Ohio → Oregon (receipt replication)** | $0.02 per GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 2.15 GB (2,250,000 × 1 KB) | 21.46 GB | $0.04 | $0.43 |
| Alarms on the 4 tables (baseline), Ohio | $0.10 per alarm-month | AmazonCloudWatch · usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA (l.117) | 4 | 4 | $0.40 | $0.40 |
| **Replication lag alarms (1 per table), Ohio** | $0.10 per alarm-month | AmazonCloudWatch · usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Secret `novapay-agent-key` (baseline) | $0.40 per secret-month | AWSSecretsManager · usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM (l.118) | 1 | 1 | $0.40 | $0.40 |
| /status checker: S3 LIST (baseline) | $0.005 per 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 (l.119) | 17,280 | 17,280 | $0.09 | $0.09 |
| /status checker: Lambda `novapay-status` (baseline) | $0.0000133334 per GB-s + $0.20 per million | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.120) | 4,263,5 GB-s + 8,640 invocations | same | $0.06 | $0.06 |
| /status checker: Scheduler every 5 min (baseline) | $1.00 per million | AWSEvents · usagetype=USE2-ScheduledInvocation (paid tier) · SKU 534HQFPF6VT4G9Y5 (l.121) | 8,640 | 8,640 | $0.01 | $0.01 |
| Payouts Lambda (invocations, batches of 1.000), Ohio | $0.20 per million | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.122) | 150 | 1,470 | $0.00 | $0.00 |
| /status checker: logs (baseline) | $0.50 per GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 (l.124) | 0.0044 GB | 0.0044 GB | $0.00 | $0.00 |
| Scheduler that wakes the payouts function, Ohio | $1.00 per million | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 (l.125) | 30 | 30 | $0.00 | $0.00 |
| **us-west-2 standby: Lambda `api` and payouts Lambda** | $0.0000133334 per GB-s + $0.20 per million | AWSLambda · USW2-Lambda-GB-Second-ARM (Tier-1) · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 standby: API Gateway HTTP** | $1.00 per million (first 300 M) | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 standby: west CloudFront** | same as CloudFront above (United States area) | AmazonCloudFront · SKU GV2WFGX37Q9PDSHF; SKU NPFD6SEH9MXS8M4J | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 standby: EventBridge (events)** | $1.00 per million | AWSEvents · USW2-Event-64K-Chunks, operation=PutEvents · SKU U8RE4E3YZBFWE22W | 0 | 0 | $0.00 | $0.00 |
| **us-west-2: payouts Scheduler (OFF)** | $1.00 per million (paid tier) | AWSEvents · USW2-ScheduledInvocation · SKU QNGCFAB5SW8AUQEB | 0 | 0 | $0.00 | $0.00 |
| **us-west-2: pages bucket replica** | $0.005 per 1.000 PUT; $0.023 per GB-month | AmazonS3 · USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6; USW2-TimedStorage-ByteHrs · SKU Z3FQZG73HYSPVABR | < 0.001 GB; PUT only on deploy | same | $0.00 | $0.00 |
| **Total (d)** | | | | | **$112.43** | **$1,112.10** |

Lines in **bold** = new pieces of (d). The others are from (c), line cited.

**Sum check:** base without the (c) replica $82.54 + new ($29.89) = **$112.43** at 1×. At 10×: $816.77 + $295.33 =
**$1,112.10**. Adding the 33 lines one by one gives the same.

**Within $3,000 at 10×?** **Yes.** $1,112.10 per month, leaving **$1,887.90**.

**Compared with (c)** ($90.43 / $895.63): (d) costs **+$22.00/month at 1×** (+24%) and **+$216.47/month at 10×**
(+24%). Almost all of the extra is keeping a second copy of all data: the 4-table replica stored for 12 months
($137.79 at 10×, against $64.37 for the payments-only replica in (c)) and a replicated S3 PUT per receipt ($112.50).

**What weighs:** cost follows the number of payments. At 10×, the most expensive piece is still `api` Lambda time
($244.46); the standby region costs nothing in compute, but costs for storing and copying every piece of data twice.

## Notes

**1. One failover day of (d) (not in the total).** A full day of NovaPay in the west, payout run included:

| Piece (us-west-2, 1 day) | Unit price | Source | 1× | 10× | $ 1× | $ 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute + invocations) | $0.0000133334 per GB-s; $0.20 per million | AWSLambda · USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 61,114,5 GB-s + 75,450 invocations | 611,145 GB-s + 754,500 | $0.83 | $8.30 |
| S3 receipt PUTs | $0.005 per 1.000 | AmazonS3 · USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6 | 75,000 | 750,000 | $0.38 | $3.75 |
| Global table writes in the west | $0.625 per million rWRU | AmazonDynamoDB · USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 160,540 | 1,605,400 | $0.10 | $1.00 |
| Replication back to Ohio (once it returns) | $0.625 per million rWRU | AmazonDynamoDB · USE2-ReplWriteRequestUnits · SKU VJ86359NFUYV4P2J | 160,540 | 1,605,400 | $0.10 | $1.00 |
| API Gateway HTTP | $1.00 per million | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 75,450 | 754,500 | $0.08 | $0.75 |
| EventBridge (events) | $1.00 per million | AWSEvents · USW2-Event-64K-Chunks · SKU U8RE4E3YZBFWE22W | 75,000 | 750,000 | $0.08 | $0.75 |
| CloudWatch Logs | $0.50 per GB | AmazonCloudWatch · USW2-DataProcessing-Bytes · SKU CWY7X4MZ4F3MP5SD | 0.05 GB | 0.46 GB | $0.02 | $0.23 |
| Payouts Lambda (1 run) | $0.0000133334 per GB-s; $0.20 per million | AWSLambda · SKU T3BEHFG5V4TZDT76; SKU 6SKZPR8753NAAQ4W | 1,060,4 GB-s + 5 | 10,604 GB-s + 49 | $0.01 | $0.14 |
| Payout reads | $0.125 per million RRU | AmazonDynamoDB · USW2-ReadRequestUnits · SKU K6UMRY3TVDVCBP56 | 75,000 | 750,000 | $0.01 | $0.09 |
| Transfer Oregon → Ohio | $0.02 per GB | AWSDataTransfer · USW2-USE2-AWS-Out-Bytes · SKU 6NWTCSQZSRK6ZHTN | 0.15 GB | 1.53 GB | $0.00 | $0.03 |
| **Total for one day in the west** | | | | | **$1.61** | **$16.04** |

Almost all of it is cost that **moves region**: the real extra of a failover day is close to $0.

**2. Outside the total (so nothing is hidden).**
- Receipt storage in the primary Ohio bucket stays out, as in (c): ~$1.32 (1×) / ~$13.19 (10×).
- S3 replication requires versioning on both buckets: old versions cost extra if receipts are overwritten.
- Global tables: in some billing modes AWS also charges the Ohio write as rWRU. Same price, so the total does not move.
- The CloudFront Function and stored logs follow note 5 of PRICES-1x-10x.md.

## Risks

| Risk | What can go wrong (plain words) | What it would cost (source and math) | Who approves the fix (POLICY.md section 6) |
|---|---|---|---|
| **R11 double payout** (the biggest) | The west scheduler is turned on while Ohio is still alive (or Ohio comes back on its own), and both regions run the 18:00 batch. Every merchant is paid twice. Same mistake as today's R1 (2 crons, 7 nights paid twice), at scale. | $20M paid per day at 10× (brief l.15) ÷ 48,200 merchants = **~$415 per merchant**; one repeated run = **up to ~$20M to recover** at 10× (~$2M at 1×). | Mei Chen (money: payouts and ledger); the scheduler lock is infra: Luis Ortega |
| **Replica lag or write conflict (ledger differs between regions)** | Copying to the west usually takes about 1 second but can lag. If Ohio goes down, the last writes may not have arrived; if both regions write the same item, the last write wins and the other disappears silently. The west ledger may differ and the payout calculated from it comes out wrong. | Estimate: at 10× the average payment is $20M ÷ 750,000 = ~$26.67 and ~8.7 payments pass per second; each minute of lag = ~520 payments = **~$13,900** missing from the west ledger. The lag alarms ($0.40/month) warn, if they have someone to notify (R8). | Mei Chen (ledger is money); architecture decision (who writes where): Dana Brooks |
| **Manual failover done wrong** | Switching to the west is manual: someone must shut Ohio off, turn on the west scheduler and repoint CloudFront. Turning it on before shutting Ohio off becomes R11; forgetting to turn it on means nobody is paid by 22:00. | Forgetting = 48,200 payouts late, ~$20M past the deadline; turning on too early = R11 (~$20M). | Priya Raman (operations and on-call, the failover runbook); Mei Chen for the money side |
| **R3, R5, R9 copied to the west** | If the second region is an exact copy, the problems go along: **R3** public receipts in two buckets; **R5** no PITR: a deletion in Ohio is copied west in ~1 s, so a replica is **not a backup**; **R9** west API with no login or rate limit. | R3: 504 receipts exposed today (ARCHITECTURE.md l.32). R5: $5,139.60 at risk today (l.34). Fixing R5 in both regions costs PITR at $0.20 per GB-month = $11.02 per region at 1× ($22.04 for both); $110.23 per region at 10× (**$220.46** for both). (d) would be ~$1,332.56 at 10×, still within $3,000. R3 and R9 are fixed at no relevant monthly cost. | R3 and R9: Sam Okafor (public access); R5: Luis Ortega (infra as code) and Rachel Kim (new monthly cost) |
| **Double cost and complexity** | Two regions to keep identical: every deploy, fix and alarm must go to both. A forgotten one drifts and is only found on failover day. | +$22.00/month at 1× and **+$216.47/month at 10×** over (c); the "doubled" part of storing and copying data is $295.33/month at 10×. The team's extra work is not in this number. | Rachel Kim (monthly cost); Dana Brooks (architecture decision) |

**Biggest risk: R11, double payout if both regions run the batch.** It costs up to ~$20M in one 10× night, while all of
(d) costs $1,112.10 per month. Before turning anything on in the west, the run needs a single "this payout was already
paid" lock that holds across both regions (spec rule 1).
