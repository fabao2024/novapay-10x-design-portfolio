# What each option costs at 1× and 10×

**Date:** 2026-12-22 · **Region:** us-east-2 (US East (Ohio)); only the second-region pieces of (c) in us-west-2 (US West (Oregon)) · **For:** Dana Brooks, CTO, and Rachel Kim, CFO · **Author:** cost-analyst (Architecture & Leadership)

**Full price, no free tier and no credits.** All prices come from the **AWS Price List** (`aws pricing get-products`,
read-only), queried on 2026-12-22 and filtered by `regionCode = us-east-2` / `location = US East (Ohio)` (CloudFront:
"United States" area). Free tiers shown in the catalogue were ignored: the paid-tier price is used. The designs are in
`architecture/options/` and the spec in `architecture/specs/10x-spec.md`.

**Assumptions (approved by the user before pricing, 2026-12-22):**
- **1×** = the real NovaPay: 4,820 merchants, 75,000 payments/day (2,250,000/month), 4,820 payouts/night
  (144,600/month), 450 refunds/day (13,500/month). **10×** = 48,200 merchants, 750,000 payments/day
  (22,500,000/month), 48,200 payouts/night (1,446,000/month), 4,500 refunds/day (135,000/month). Source: brief
  l.13-18, spec l.18-23. Month = 30 days; fixed pieces = 730 h.
- Deadline 18:00-22:00 Central; budget up to $3,000/month at 10× (Dana's answers, spec l.33-35 and 42-43).
- **Per payment:** 2 on-demand DynamoDB writes (payments + ledger), 1 EventBridge event, 1 S3 PUT (receipt),
  1 API Gateway HTTP request, 1 `api` Lambda invocation at 256 MB arm64 of ~3.24 s (= 0.81 GB-s), 2 HTTPS requests
  and ~100 KB on CloudFront, ~650 bytes of logs per Lambda invocation. Items ≤ 1 KB (1 write = 1 WRU).
- **Refund:** 2 writes + 1 API call. **Payout:** 2 writes (payouts + ledger) + reading the day's payments (75,000 per
  night at 1×, 750,000 at 10×; 1 RRU per item read, the most expensive case).
- **DynamoDB storage:** 12 months of ~1 KB items (all of a month's writes × 12).
- **(a):** t4g.small Linux on-demand, unlimited mode, on for 35 h/month at 1× and 137.5 h/month at 10×. Surplus CPU
  credits: 100% CPU only during the run (35 min/night at 1×, 240 min at 10×), 1.6 vCPU-h per hour of run. 8 GiB gp3
  EBS all month; public IPv4 only while on; 4 server alarms; custom metric prorated by hours on.
- **(b)/(c):** no server, disk, IP, custom metric or the 4 server alarms. Payouts Lambda 512 MB arm64, ~0.44 s per
  payout, in batches of 1,000 (5 invocations/night at 1×, 49 at 10×). Scheduler: 1 call/night.
- **(c):** everything in (b) + us-west-2 for Checkout only, on standby (0% of traffic): global replica of the
  payments table. West Lambda/API Gateway/CloudFront at $0 in normal operation.
- **Common baseline:** the fixed pieces of `architecture/PRICES.md` (secret, /status checker every 5 min, alarms on
  the 4 tables).
- Units: GB = 2^30 bytes, KB = 1,024 bytes. Money in whole cents (POLICY.md section 4): each line is rounded to the
  cent and the total is the sum of the lines.
- Everything is an **estimate** from these assumptions, not real spend (Cost Explorer was not queried).

## Option (a): keep the legacy server, bigger (t4g.small)

| Piece | Unit price | Source | Quantity 1× | Quantity 10× | $/month 1× | $/month 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute, 256 MB arm64) | $0.0000133334 per GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1, up to 7.5 billion GB-s) · SKU CHGDQQ3YSPF93CBA | 1,833,435 GB-s (2,263,500 invocations × 0.81) | 18,334,350 GB-s (22,635,000 × 0.81) | $24.45 | $244.46 |
| CloudFront (data out to the internet) | $0.085 per GB (first 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214.58 GB (2,250,000 × 100 KB) | 2,145,77 GB | $18.24 | $182.39 |
| DynamoDB (storage, 12 months) | $0.25 per GB-month | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (paid tier) · SKU GAHPNMT39TQ47AGG | 55.12 GB (4,816,200 × 12 items × 1 KB) | 551.17 GB (48,162,000 × 12 × 1 KB) | $13.78 | $137.79 |
| S3 (receipt PUTs) | $0.005 per 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2,250,000 PUT | 22,500,000 PUT | $11.25 | $112.50 |
| CloudFront (HTTPS requests) | $0.0100 per 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4,500,000 | 45,000,000 | $4.50 | $45.00 |
| DynamoDB (on-demand writes) | $0.625 per million WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4,816,200 (2 × (2,250,000 + 13,500 + 144,600)) | 48,162,000 | $3.01 | $30.10 |
| API Gateway HTTP (requests) | $1.00 per million (first 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2,263,500 (payments + refunds) | 22,635,000 | $2.26 | $22.64 |
| EventBridge (events) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2,250,000 | 22,500,000 | $2.25 | $22.50 |
| Server surplus CPU credits (unlimited) | $0.04 per vCPU-h | AmazonEC2 · regionCode=us-east-2, usagetype=USE2-CPUCredits:t4g · SKU V5ZF9HZP5VTU976N | 28 vCPU-h (17.5 h of run × 1.6) | 192 vCPU-h (120 h × 1.6) | $1.12 | $7.68 |
| CloudWatch Logs (ingestion) | $0.50 per GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1.37 GB (2,263,500 × 650 B) | 13.70 GB | $0.69 | $6.85 |
| Lambda `api` (invocations) | $0.20 per million | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2,263,500 | 22,635,000 | $0.45 | $4.53 |
| DynamoDB (payout reads) | $0.125 per million RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2,250,000 (75,000 × 30) | 22,500,000 | $0.28 | $2.81 |
| Payouts server EC2 t4g.small | $0.0168 per hour | AmazonEC2 · instanceType=t4g.small, location=US East (Ohio), operatingSystem=Linux, tenancy=Shared, preInstalledSw=NA, capacitystatus=Used · SKU YM2XN39USBQN9AZ5 | 35 h | 137.5 h | $0.59 | $2.31 |
| Server public IPv4 | $0.005 per hour | AmazonVPC · regionCode=us-east-2, usagetype=USE2-PublicIPv4:InUseAddress · SKU 8HFJK44D9234XNWA | 35 h | 137.5 h | $0.18 | $0.69 |
| Server disk (EBS gp3 8 GiB) | $0.08 per GB-month | AmazonEC2 · location=US East (Ohio), productFamily=Storage, volumeApiName=gp3 · SKU M6UGCCQ3CDJQAA37 | 8 GB × 1 month | 8 GB × 1 month | $0.64 | $0.64 |
| Server alarms (CPU, disco, status-check, idle-stop) | $0.10 per alarm-month | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Alarms on the 4 tables (baseline) | $0.10 per alarm-month | idem · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Secret `novapay-agent-key` (baseline) | $0.40 per secret-month | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| /status checker: S3 LIST (baseline) | $0.005 per 1.000 LIST | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17,280 | 17,280 | $0.09 | $0.09 |
| Server custom metric (DiskUsedPercent) | $0.30 per metric-month (prorated by hour) + $0.01 per 1.000 calls | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:MetricMonitorUsage (first 10.000) · SKU XK7C3D2X45XTHURD; usagetype=USE2-CW:Requests · SKU EPEDMD8JEQSJS958 | 35 h + 420 calls | 137.5 h + 1.650 calls | $0.02 | $0.07 |
| /status checker: Lambda `novapay-status` (baseline) | $0.0000133334 per GB-s + $0.20 per million | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4,263,5 GB-s + 8,640 invocations | same | $0.06 | $0.06 |
| /status checker: Scheduler every 5 min (baseline) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (paid tier) · SKU 534HQFPF6VT4G9Y5 | 8,640 | 8,640 | $0.01 | $0.01 |
| /status checker: logs (baseline) | $0.50 per GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0.0044 GB | 0.0044 GB | $0.00 | $0.00 |
| Payout "wake-up" Scheduler | $1.00 per million | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (a)** | | | | | **$85.07** | **$824.32** |

## Option (b): scheduler + serverless payouts function (no server)

| Piece | Unit price | Source | Quantity 1× | Quantity 10× | $/month 1× | $/month 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute, 256 MB arm64) | $0.0000133334 per GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 1,833,435 GB-s | 18,334,350 GB-s | $24.45 | $244.46 |
| CloudFront (data out to the internet) | $0.085 per GB (first 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214.58 GB | 2,145,77 GB | $18.24 | $182.39 |
| DynamoDB (storage, 12 months) | $0.25 per GB-month | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (paid tier) · SKU GAHPNMT39TQ47AGG | 55.12 GB | 551.17 GB | $13.78 | $137.79 |
| S3 (receipt PUTs) | $0.005 per 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2,250,000 | 22,500,000 | $11.25 | $112.50 |
| CloudFront (HTTPS requests) | $0.0100 per 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4,500,000 | 45,000,000 | $4.50 | $45.00 |
| DynamoDB (on-demand writes) | $0.625 per million WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4,816,200 | 48,162,000 | $3.01 | $30.10 |
| API Gateway HTTP (requests) | $1.00 per million (first 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2,263,500 | 22,635,000 | $2.26 | $22.64 |
| EventBridge (events) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2,250,000 | 22,500,000 | $2.25 | $22.50 |
| CloudWatch Logs (ingestion) | $0.50 per GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1.37 GB ((2,263,500 + 150) × 650 B) | 13.70 GB ((22,635,000 + 1,470) × 650 B) | $0.69 | $6.85 |
| Lambda `api` (invocations) | $0.20 per million | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2,263,500 | 22,635,000 | $0.45 | $4.53 |
| Payouts Lambda (compute, 512 MB arm64) | $0.0000133334 per GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 31,812 GB-s (144,600 × 0.5 GB × 0.44 s) | 318,120 GB-s | $0.42 | $4.24 |
| DynamoDB (payout reads) | $0.125 per million RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2,250,000 | 22,500,000 | $0.28 | $2.81 |
| Alarms on the 4 tables (baseline) | $0.10 per alarm-month | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Secret `novapay-agent-key` (baseline) | $0.40 per secret-month | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| /status checker: S3 LIST (baseline) | $0.005 per 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17,280 | 17,280 | $0.09 | $0.09 |
| /status checker: Lambda `novapay-status` (baseline) | $0.0000133334 per GB-s + $0.20 per million | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4,263,5 GB-s + 8,640 invocations | same | $0.06 | $0.06 |
| /status checker: Scheduler every 5 min (baseline) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (paid tier) · SKU 534HQFPF6VT4G9Y5 | 8,640 | 8,640 | $0.01 | $0.01 |
| Payouts Lambda (invocations, batches of 1.000) | $0.20 per million | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 150 (5/night) | 1,470 (49/night) | $0.00 | $0.00 |
| /status checker: logs (baseline) | $0.50 per GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0.0044 GB | 0.0044 GB | $0.00 | $0.00 |
| Scheduler that wakes the payouts function | $1.00 per million | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (b)** | | | | | **$82.54** | **$816.77** |

## Option (c): (b) + second region us-west-2 for Checkout only (standby)

| Piece | Unit price | Source | Quantity 1× | Quantity 10× | $/month 1× | $/month 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute, 256 MB arm64) | $0.0000133334 per GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 1,833,435 GB-s | 18,334,350 GB-s | $24.45 | $244.46 |
| CloudFront (data out to the internet) | $0.085 per GB (first 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214.58 GB | 2,145,77 GB | $18.24 | $182.39 |
| DynamoDB (storage, 12 months) | $0.25 per GB-month | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (paid tier) · SKU GAHPNMT39TQ47AGG | 55.12 GB | 551.17 GB | $13.78 | $137.79 |
| S3 (receipt PUTs) | $0.005 per 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2,250,000 | 22,500,000 | $11.25 | $112.50 |
| Payments table replica in us-west-2 (storage, 12 months) | $0.25 per GB-month | AmazonDynamoDB · regionCode=us-west-2, usagetype=USW2-TimedStorage-ByteHrs (paid tier) · SKU UNCJFSHZ2ZQGDPJV | 25.75 GB (2,250,000 × 12 × 1 KB) | 257.49 GB | $6.44 | $64.37 |
| CloudFront (HTTPS requests) | $0.0100 per 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4,500,000 | 45,000,000 | $4.50 | $45.00 |
| DynamoDB (on-demand writes) | $0.625 per million WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4,816,200 | 48,162,000 | $3.01 | $30.10 |
| API Gateway HTTP (requests) | $1.00 per million (first 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2,263,500 | 22,635,000 | $2.26 | $22.64 |
| EventBridge (events) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2,250,000 | 22,500,000 | $2.25 | $22.50 |
| Replicated writes in us-west-2 (payments table) | $0.625 per million rWRU | AmazonDynamoDB · regionCode=us-west-2, usagetype=USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 2,250,000 | 22,500,000 | $1.41 | $14.06 |
| CloudWatch Logs (ingestion) | $0.50 per GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1.37 GB | 13.70 GB | $0.69 | $6.85 |
| Lambda `api` (invocations) | $0.20 per million | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2,263,500 | 22,635,000 | $0.45 | $4.53 |
| Payouts Lambda (compute, 512 MB arm64) | $0.0000133334 per GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 31,812 GB-s | 318,120 GB-s | $0.42 | $4.24 |
| DynamoDB (payout reads) | $0.125 per million RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2,250,000 | 22,500,000 | $0.28 | $2.81 |
| Transfer Ohio → Oregon (replication) | $0.02 per GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 2.15 GB (2,250,000 × 1 KB) | 21.46 GB | $0.04 | $0.43 |
| Alarms on the 4 tables (baseline) | $0.10 per alarm-month | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Secret `novapay-agent-key` (baseline) | $0.40 per secret-month | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| /status checker: S3 LIST (baseline) | $0.005 per 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17,280 | 17,280 | $0.09 | $0.09 |
| /status checker: Lambda `novapay-status` (baseline) | $0.0000133334 per GB-s + $0.20 per million | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4,263,5 GB-s + 8,640 invocations | same | $0.06 | $0.06 |
| /status checker: Scheduler every 5 min (baseline) | $1.00 per million | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (paid tier) · SKU 534HQFPF6VT4G9Y5 | 8,640 | 8,640 | $0.01 | $0.01 |
| Payouts Lambda (invocations, batches of 1.000) | $0.20 per million | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 150 | 1,470 | $0.00 | $0.00 |
| Lambda `api` + API Gateway in us-west-2 (standby, 0% of traffic) | $0.0000133334 per GB-s + $0.20 per million; $1.00 per million requests | AWSLambda · regionCode=us-west-2, USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W; AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 0 | 0 | $0.00 | $0.00 |
| /status checker: logs (baseline) | $0.50 per GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0.0044 GB | 0.0044 GB | $0.00 | $0.00 |
| Scheduler that wakes the payouts function | $1.00 per million | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (c)** | | | | | **$90.43** | **$895.63** |

(CloudFront is a single one for both regions and is already in the lines above.)

## Summary

| Option | $/month 1× | $/month 10× | Within $3,000 at 10×? | Biggest item at 10× |
|---|---|---|---|---|
| (a) bigger legacy server (t4g.small) | $85.07 | $824.32 | Yes ($2,175.68 to spare) | Lambda `api` compute, $244.46 |
| (b) scheduler + serverless function | $82.54 | $816.77 | Yes ($2,183.23 to spare) | Lambda `api` compute, $244.46 |
| (c) (b) + Checkout in us-west-2 | $90.43 | $895.63 | Yes ($2,104.37 to spare) | Lambda `api` compute, $244.46 |

**What weighs:** in every option, ~98% of the bill is payment traffic, the same in all three: `api` Lambda time (3.24 s
per payment), page delivery through CloudFront, 12 months of DynamoDB items and the receipt written to S3 on every
payment. The choice between (a), (b) and (c) barely moves the total: at 10×, (b) costs $7.55 less than (a) (the server
and its accessories add up to $11.79; the payouts function, $4.24) and (c) costs $78.86 more than (b).

## Notes

**1. Sensitivity: t4g.xlarge in (a) (not in the total).** If the server must be a t4g.xlarge (4 vCPU) to meet the
deadline: $0.1344 per hour (SKU XX8FRUYWYE53X9B4) × 137.5 h = **$18.48/month** at 10×, against $2.31 for t4g.small
(+$16.17). Instance only; CPU credits for an xlarge were not recalculated. Even so, (a) stays near $840 at 10×.

**2. One failover day of (c) (not in the total).** A full day of Checkout in the west:

| Piece (us-west-2, 1 day) | Unit price | Source | 1× | 10× | $ 1× | $ 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (compute + invocations) | $0.0000133334 per GB-s; $0.20 per million | AWSLambda · USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 60,750 GB-s + 75,000 invocations | 607,500 GB-s + 750,000 | $0.83 | $8.25 |
| API Gateway HTTP | $1.00 per million | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 75,000 | 750,000 | $0.08 | $0.75 |
| Global table write in the west | $0.625 per million rWRU | AmazonDynamoDB · USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 75,000 | 750,000 | $0.05 | $0.47 |
| Replication back to Ohio | $0.625 per million rWRU | AmazonDynamoDB · USE2-ReplWriteRequestUnits · SKU VJ86359NFUYV4P2J | 75,000 | 750,000 | $0.05 | $0.47 |
| Transfer Oregon → Ohio | $0.02 per GB | AWSDataTransfer · USW2-USE2-AWS-Out-Bytes · SKU 6NWTCSQZSRK6ZHTN | 0.07 GB | 0.72 GB | $0.00 | $0.01 |
| **Total for one day in the west** | | | | | **$1.01** | **$9.95** |

This is cost that **moves region**, not new cost: on failover day, Ohio stops paying for the same calls. The real extra
of a failover day is close to $0. Receipts (S3) and events (EventBridge) in the west are not counted ("Checkout only").

**3. Warning: (a) with t4g.small may not fit in 4 hours.** The price assumes the 10× run finishes in 240 min. But
today's t4g.micro and the t4g.small have the same 2 vCPU; the small only has more memory and a higher CPU baseline
(20% vs 10%). In unlimited mode both can already use 100% of the 2 vCPU, so if the run is CPU-bound, the small may take
the same ~6 hours and **miss the 22:00 deadline**. A bigger machine only helps if the payouts program uses several
cores at once, which nobody has measured. (a) is cheap; its risk is the deadline, not the money.

**4. Open point: the ledger in (c).** Only the payments table is replicated (approved assumption). In a failover, the
west Checkout writes the payment to the replica, but the ledger stays only in Ohio: if Ohio is out, the second write of
each payment has nowhere to go, and payments and ledger may diverge. This is a money decision (owner: Mei Chen,
Payments; final decision: Dana). If the ledger also becomes a global table, the estimated extra is **about
$8.45/month at 1× and $84.41/month at 10×**; (c) would be ~$98.88 and ~$980.04, still within $3,000.

**5. Left out of the assumptions (not added; so nothing is hidden).**
- Receipt storage in S3: ~2.2 KB per receipt; 12 months would be ~57 GB at 1× (~573 GB at 10×) × $0.023 per GB-month
  ≈ $1.32 ($13.19).
- CloudFront Function `novapay-rewrite`, if it runs on every request: ≈ $0.45 ($4.50).
- Stored logs ($0.03 per GB-month): depends on retention. With infinite retention, about +$0.04 (+$0.41) each month.
- Payout reads were counted as 1 RRU per item (worst case). A sequential Query would cost less.

## How it was calculated

Money in `Decimal` and whole cents; each line rounded and added. Each line is quantity × unit price from the tables
above (for example, `api` Lambda at 1×: 2,263,500 × 0.81 GB-s = 1,833,435 GB-s → $24.45).
