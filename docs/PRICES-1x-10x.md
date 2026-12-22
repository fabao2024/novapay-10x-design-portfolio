# Quanto custa cada opção em 1× e em 10×

**Data:** 22/12/2026 · **Região:** us-east-2 (US East (Ohio)); só as peças da segunda região da (c) em us-west-2 (US West (Oregon)) · **Para:** Dana Brooks, CTO, e Rachel Kim, CFO · **Autor:** cost-analyst (Arquitetura & Liderança)

**Preço cheio, sem cota gratuita e sem créditos.** Todos os preços vêm do **AWS Price List** (`aws pricing get-products`,
endpoint us-east-1, só leitura), consultados em 22/12/2026, filtrados por `regionCode = us-east-2` /
`location = US East (Ohio)` (CloudFront: área "United States"). As faixas grátis que o catálogo mostra (25 GB do
DynamoDB, 14 milhões do Scheduler) foram ignoradas: usei o preço da faixa paga. O desenho das opções está em
`architecture/options/` (a, b, c, side-by-side) e a spec em `architecture/specs/10x-spec.md`.

**Premissas (aprovadas pelo usuário, "Pode ir", 22/12/2026):**
- **1×** = NovaPay real: 4.820 lojistas, 75.000 pagamentos/dia (2.250.000/mês), 4.820 payouts/noite (144.600/mês),
  450 reembolsos/dia (13.500/mês). **10×** = 48.200 lojistas, 750.000 pagamentos/dia (22.500.000/mês), 48.200
  payouts/noite (1.446.000/mês), 4.500 reembolsos/dia (135.000/mês). Fonte: brief l.13-18, spec l.18-23.
  Mês = 30 dias; peças fixas = 730 h.
- Prazo 18:00-22:00 Central; orçamento até $3.000/mês em 10× (respostas da Dana, spec l.33-35 e 42-43).
- **Por pagamento:** 2 gravações DynamoDB on-demand (pagamentos + ledger), 1 evento EventBridge, 1 PUT S3 (recibo),
  1 requisição API Gateway HTTP, 1 chamada Lambda `api` 256 MB arm64 de ~3,24 s (= 0,81 GB-s), 2 requisições
  HTTPS e ~100 KB no CloudFront, ~650 bytes de log por chamada de Lambda. Itens ≤ 1 KB (1 gravação = 1 WRU).
- **Reembolso:** 2 gravações + 1 chamada de API (API Gateway + Lambda `api`, mesmo perfil).
  **Payout:** 2 gravações (payouts + ledger) + leitura dos pagamentos do dia (75.000/noite em 1×, 750.000 em 10×;
  contei 1 RRU por item lido, o caso mais caro).
- **Armazenamento DynamoDB:** 12 meses de itens de ~1 KB (todas as gravações do mês × 12).
- **(a):** t4g.small Linux on-demand, modo unlimited, ligado 35 h/mês em 1× ((5+35+30) min × 30) e 137,5 h/mês
  em 10× ((5+240+30) min × 30). Créditos de CPU excedentes: 100% de CPU só durante a rodada (35 min/noite em 1×,
  240 min em 10×), 2 vCPU − 0,4 vCPU de base (20% × 2) = 1,6 vCPU-h por hora de rodada. EBS gp3 8 GiB o mês todo;
  IPv4 público só nas horas ligadas; 4 alarmes do servidor; métrica customizada rateada pelas horas ligadas, com
  1 PutMetricData a cada 5 min ligado.
- **(b)/(c):** sem servidor, disco, IP, métrica customizada e os 4 alarmes do servidor. Lambda de payouts 512 MB
  arm64, ~0,44 s por payout (4.820 × 0,5 GB × 0,44 s = 1.060,4 GB-s/noite em 1×; 10.604 em 10×), em lotes de 1.000
  (5 chamadas/noite em 1×, 49 em 10×). Scheduler: 1 chamada/noite (vale também para o "despertador" da (a)).
- **(c):** tudo da (b) + us-west-2 só para o Checkout, em espera (0% do tráfego): réplica global da tabela de
  pagamentos (1 gravação replicada por gravação na tabela de pagamentos, armazenamento da réplica, ~1 KB de
  transferência entre regiões por gravação). Lambda/API Gateway/CloudFront do oeste a $0 em operação normal.
- **Base comum às 3 opções:** as peças fixas de `architecture/PRICES.md` (segredo, verificador /status a cada 5 min,
  alarmes das 4 tabelas) com as mesmas quantidades de lá.
- Unidades: GB = 2^30 bytes, KB = 1.024 bytes. Contas em centavos inteiros (POLICY.md seção 4): cada linha é
  arredondada para o centavo e o total é a soma das linhas. Quantidades com ponto de milhar e vírgula decimal
  (padrão brasileiro); dólares como $X.XX.
- Tudo é **estimativa** a partir dessas premissas, não gasto real (o Cost Explorer não foi consultado).

## Opção (a): manter o servidor antigo, maior (t4g.small)

| Peça | Preço unitário | Fonte | Quantidade 1× | Quantidade 10× | $/mês 1× | $/mês 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação, 256 MB arm64) | $0.0000133334 por GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1, até 7,5 bi GB-s) · SKU CHGDQQ3YSPF93CBA | 1.833.435 GB-s (2.263.500 chamadas × 0,81) | 18.334.350 GB-s (22.635.000 × 0,81) | $24.45 | $244.46 |
| CloudFront (dados para a internet) | $0.085 por GB (primeiros 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214,58 GB (2.250.000 × 100 KB) | 2.145,77 GB | $18.24 | $182.39 |
| DynamoDB (armazenamento, 12 meses) | $0.25 por GB-mês | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (faixa paga) · SKU GAHPNMT39TQ47AGG | 55,12 GB (4.816.200 × 12 itens × 1 KB) | 551,17 GB (48.162.000 × 12 × 1 KB) | $13.78 | $137.79 |
| S3 (PUT de recibos) | $0.005 por 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2.250.000 PUT | 22.500.000 PUT | $11.25 | $112.50 |
| CloudFront (requisições HTTPS) | $0.0100 por 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4.500.000 | 45.000.000 | $4.50 | $45.00 |
| DynamoDB (gravações on-demand) | $0.625 por milhão de WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4.816.200 (2 × (2.250.000 + 13.500 + 144.600)) | 48.162.000 | $3.01 | $30.10 |
| API Gateway HTTP (requisições) | $1.00 por milhão (primeiros 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2.263.500 (pagamentos + reembolsos) | 22.635.000 | $2.26 | $22.64 |
| EventBridge (eventos) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2.250.000 | 22.500.000 | $2.25 | $22.50 |
| Créditos de CPU excedentes do servidor (unlimited) | $0.04 por vCPU-h | AmazonEC2 · regionCode=us-east-2, usagetype=USE2-CPUCredits:t4g · SKU V5ZF9HZP5VTU976N | 28 vCPU-h (17,5 h de rodada × 1,6) | 192 vCPU-h (120 h × 1,6) | $1.12 | $7.68 |
| CloudWatch Logs (gravação) | $0.50 por GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1,37 GB (2.263.500 × 650 B) | 13,70 GB | $0.69 | $6.85 |
| Lambda `api` (chamadas) | $0.20 por milhão | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2.263.500 | 22.635.000 | $0.45 | $4.53 |
| DynamoDB (leituras dos payouts) | $0.125 por milhão de RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2.250.000 (75.000 × 30) | 22.500.000 | $0.28 | $2.81 |
| Servidor de payouts EC2 t4g.small | $0.0168 por hora | AmazonEC2 · instanceType=t4g.small, location=US East (Ohio), operatingSystem=Linux, tenancy=Shared, preInstalledSw=NA, capacitystatus=Used · SKU YM2XN39USBQN9AZ5 | 35 h | 137,5 h | $0.59 | $2.31 |
| IPv4 público do servidor | $0.005 por hora | AmazonVPC · regionCode=us-east-2, usagetype=USE2-PublicIPv4:InUseAddress · SKU 8HFJK44D9234XNWA | 35 h | 137,5 h | $0.18 | $0.69 |
| Disco do servidor (EBS gp3 8 GiB) | $0.08 por GB-mês | AmazonEC2 · location=US East (Ohio), productFamily=Storage, volumeApiName=gp3 · SKU M6UGCCQ3CDJQAA37 | 8 GB × 1 mês | 8 GB × 1 mês | $0.64 | $0.64 |
| Alarmes do servidor (CPU, disco, status-check, idle-stop) | $0.10 por alarme-mês | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Alarmes das 4 tabelas (base) | $0.10 por alarme-mês | idem · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Segredo `novapay-agent-key` (base) | $0.40 por segredo-mês | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| Verificador /status: LIST no S3 (base) | $0.005 por 1.000 LIST | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17.280 | 17.280 | $0.09 | $0.09 |
| Métrica customizada do servidor (DiskUsedPercent) | $0.30 por métrica-mês (rateada por hora) + $0.01 por 1.000 chamadas | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:MetricMonitorUsage (primeiras 10.000) · SKU XK7C3D2X45XTHURD; usagetype=USE2-CW:Requests · SKU EPEDMD8JEQSJS958 | 35 h + 420 chamadas | 137,5 h + 1.650 chamadas | $0.02 | $0.07 |
| Verificador /status: Lambda `novapay-status` (base) | $0.0000133334 por GB-s + $0.20 por milhão | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4.263,5 GB-s + 8.640 chamadas | igual | $0.06 | $0.06 |
| Verificador /status: Scheduler a cada 5 min (base) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (faixa paga) · SKU 534HQFPF6VT4G9Y5 | 8.640 | 8.640 | $0.01 | $0.01 |
| Verificador /status: logs (base) | $0.50 por GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0,0044 GB | 0,0044 GB | $0.00 | $0.00 |
| Scheduler "despertador" do payout | $1.00 por milhão | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (a)** | | | | | **$85.07** | **$824.32** |

## Opção (b): scheduler + função de payouts serverless (sem servidor)

| Peça | Preço unitário | Fonte | Quantidade 1× | Quantidade 10× | $/mês 1× | $/mês 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação, 256 MB arm64) | $0.0000133334 por GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 1.833.435 GB-s | 18.334.350 GB-s | $24.45 | $244.46 |
| CloudFront (dados para a internet) | $0.085 por GB (primeiros 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214,58 GB | 2.145,77 GB | $18.24 | $182.39 |
| DynamoDB (armazenamento, 12 meses) | $0.25 por GB-mês | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (faixa paga) · SKU GAHPNMT39TQ47AGG | 55,12 GB | 551,17 GB | $13.78 | $137.79 |
| S3 (PUT de recibos) | $0.005 por 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2.250.000 | 22.500.000 | $11.25 | $112.50 |
| CloudFront (requisições HTTPS) | $0.0100 por 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4.500.000 | 45.000.000 | $4.50 | $45.00 |
| DynamoDB (gravações on-demand) | $0.625 por milhão de WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4.816.200 | 48.162.000 | $3.01 | $30.10 |
| API Gateway HTTP (requisições) | $1.00 por milhão (primeiros 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2.263.500 | 22.635.000 | $2.26 | $22.64 |
| EventBridge (eventos) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2.250.000 | 22.500.000 | $2.25 | $22.50 |
| CloudWatch Logs (gravação) | $0.50 por GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1,37 GB ((2.263.500 + 150) × 650 B) | 13,70 GB ((22.635.000 + 1.470) × 650 B) | $0.69 | $6.85 |
| Lambda `api` (chamadas) | $0.20 por milhão | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2.263.500 | 22.635.000 | $0.45 | $4.53 |
| Lambda de payouts (computação, 512 MB arm64) | $0.0000133334 por GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 31.812 GB-s (144.600 × 0,5 GB × 0,44 s) | 318.120 GB-s | $0.42 | $4.24 |
| DynamoDB (leituras dos payouts) | $0.125 por milhão de RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2.250.000 | 22.500.000 | $0.28 | $2.81 |
| Alarmes das 4 tabelas (base) | $0.10 por alarme-mês | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Segredo `novapay-agent-key` (base) | $0.40 por segredo-mês | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| Verificador /status: LIST no S3 (base) | $0.005 por 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17.280 | 17.280 | $0.09 | $0.09 |
| Verificador /status: Lambda `novapay-status` (base) | $0.0000133334 por GB-s + $0.20 por milhão | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4.263,5 GB-s + 8.640 chamadas | igual | $0.06 | $0.06 |
| Verificador /status: Scheduler a cada 5 min (base) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (faixa paga) · SKU 534HQFPF6VT4G9Y5 | 8.640 | 8.640 | $0.01 | $0.01 |
| Lambda de payouts (chamadas, lotes de 1.000) | $0.20 por milhão | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 150 (5/noite) | 1.470 (49/noite) | $0.00 | $0.00 |
| Verificador /status: logs (base) | $0.50 por GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0,0044 GB | 0,0044 GB | $0.00 | $0.00 |
| Scheduler que acorda a função de payouts | $1.00 por milhão | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (b)** | | | | | **$82.54** | **$816.77** |

## Opção (c): a (b) + segunda região us-west-2 só para o Checkout (em espera)

| Peça | Preço unitário | Fonte | Quantidade 1× | Quantidade 10× | $/mês 1× | $/mês 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação, 256 MB arm64) | $0.0000133334 por GB-s | AWSLambda · regionCode=us-east-2, usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 1.833.435 GB-s | 18.334.350 GB-s | $24.45 | $244.46 |
| CloudFront (dados para a internet) | $0.085 por GB (primeiros 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF | 214,58 GB | 2.145,77 GB | $18.24 | $182.39 |
| DynamoDB (armazenamento, 12 meses) | $0.25 por GB-mês | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-TimedStorage-ByteHrs (faixa paga) · SKU GAHPNMT39TQ47AGG | 55,12 GB | 551,17 GB | $13.78 | $137.79 |
| S3 (PUT de recibos) | $0.005 por 1.000 PUT | AmazonS3 · regionCode=us-east-2, usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 2.250.000 | 22.500.000 | $11.25 | $112.50 |
| Réplica da tabela de pagamentos em us-west-2 (armazenamento, 12 meses) | $0.25 por GB-mês | AmazonDynamoDB · regionCode=us-west-2, usagetype=USW2-TimedStorage-ByteHrs (faixa paga) · SKU UNCJFSHZ2ZQGDPJV | 25,75 GB (2.250.000 × 12 × 1 KB) | 257,49 GB | $6.44 | $64.37 |
| CloudFront (requisições HTTPS) | $0.0100 por 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J | 4.500.000 | 45.000.000 | $4.50 | $45.00 |
| DynamoDB (gravações on-demand) | $0.625 por milhão de WRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 | 4.816.200 | 48.162.000 | $3.01 | $30.10 |
| API Gateway HTTP (requisições) | $1.00 por milhão (primeiros 300 M) | AmazonApiGateway · regionCode=us-east-2, usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB | 2.263.500 | 22.635.000 | $2.26 | $22.64 |
| EventBridge (eventos) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z | 2.250.000 | 22.500.000 | $2.25 | $22.50 |
| Gravações replicadas em us-west-2 (tabela de pagamentos) | $0.625 por milhão de rWRU | AmazonDynamoDB · regionCode=us-west-2, usagetype=USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 2.250.000 | 22.500.000 | $1.41 | $14.06 |
| CloudWatch Logs (gravação) | $0.50 por GB | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 1,37 GB | 13,70 GB | $0.69 | $6.85 |
| Lambda `api` (chamadas) | $0.20 por milhão | AWSLambda · regionCode=us-east-2, usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 2.263.500 | 22.635.000 | $0.45 | $4.53 |
| Lambda de payouts (computação, 512 MB arm64) | $0.0000133334 por GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA | 31.812 GB-s | 318.120 GB-s | $0.42 | $4.24 |
| DynamoDB (leituras dos payouts) | $0.125 por milhão de RRU | AmazonDynamoDB · regionCode=us-east-2, usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE | 2.250.000 | 22.500.000 | $0.28 | $2.81 |
| Transferência Ohio → Oregon (replicação) | $0.02 por GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 2,15 GB (2.250.000 × 1 KB) | 21,46 GB | $0.04 | $0.43 |
| Alarmes das 4 tabelas (base) | $0.10 por alarme-mês | AmazonCloudWatch · regionCode=us-east-2, usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Segredo `novapay-agent-key` (base) | $0.40 por segredo-mês | AWSSecretsManager · regionCode=us-east-2, usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM | 1 | 1 | $0.40 | $0.40 |
| Verificador /status: LIST no S3 (base) | $0.005 por 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 | 17.280 | 17.280 | $0.09 | $0.09 |
| Verificador /status: Lambda `novapay-status` (base) | $0.0000133334 por GB-s + $0.20 por milhão | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 4.263,5 GB-s + 8.640 chamadas | igual | $0.06 | $0.06 |
| Verificador /status: Scheduler a cada 5 min (base) | $1.00 por milhão | AWSEvents · regionCode=us-east-2, usagetype=USE2-ScheduledInvocation (faixa paga) · SKU 534HQFPF6VT4G9Y5 | 8.640 | 8.640 | $0.01 | $0.01 |
| Lambda de payouts (chamadas, lotes de 1.000) | $0.20 por milhão | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 | 150 | 1.470 | $0.00 | $0.00 |
| Lambda `api` + API Gateway em us-west-2 (em espera, 0% do tráfego) | $0.0000133334 por GB-s + $0.20 por milhão; $1.00 por milhão de requisições | AWSLambda · regionCode=us-west-2, USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W; AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 0 | 0 | $0.00 | $0.00 |
| Verificador /status: logs (base) | $0.50 por GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 | 0,0044 GB | 0,0044 GB | $0.00 | $0.00 |
| Scheduler que acorda a função de payouts | $1.00 por milhão | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 | 30 | 30 | $0.00 | $0.00 |
| **Total (c)** | | | | | **$90.43** | **$895.63** |

(O CloudFront é um só para as duas regiões e já está nas linhas de cima: trocar a origem para o oeste não muda o preço.)

## Resumo

| Opção | $/mês 1× | $/mês 10× | Dentro de $3.000 em 10×? | Maior peça em 10× |
|---|---|---|---|---|
| (a) servidor antigo maior (t4g.small) | $85.07 | $824.32 | Sim (sobram $2,175.68) | Lambda `api` computação, $244.46 |
| (b) scheduler + função serverless | $82.54 | $816.77 | Sim (sobram $2,183.23) | Lambda `api` computação, $244.46 |
| (c) (b) + Checkout em us-west-2 | $90.43 | $895.63 | Sim (sobram $2,104.37) | Lambda `api` computação, $244.46 |

**O que pesa:** em todas as opções, ~98% da conta é o tráfego de pagamentos, igual nas três: o tempo da Lambda `api`
(3,24 s por pagamento), a entrega das páginas pelo CloudFront, 12 meses de itens guardados no DynamoDB e o recibo
gravado no S3 a cada pagamento. A escolha entre (a), (b) e (c) mexe pouco no total: em 10×, a (b) custa $7.55 a menos
que a (a) (o servidor e seus acessórios somam $11.79; a função de payouts, $4.24) e a (c) custa $78.86 a mais que a (b)
(a réplica no oeste).

## Notas

**1. Sensibilidade: t4g.xlarge na (a) (não entra no total).** Se o servidor precisar ser um t4g.xlarge (4 vCPU)
para caber no prazo: $0.1344 por hora (AmazonEC2 · instanceType=t4g.xlarge, location=US East (Ohio),
operatingSystem=Linux, tenancy=Shared, preInstalledSw=NA, capacitystatus=Used · SKU XX8FRUYWYE53X9B4) × 137,5 h =
**$18.48/mês** em 10×, contra $2.31 do t4g.small (+$16.17). Só a instância; os créditos de CPU de um xlarge seriam
outra conta (4 vCPU, outra base) e não foram refeitos. Mesmo com esse extra, a (a) fica perto de $840 em 10×.

**2. Um dia de failover da (c) (não entra no total).** Um dia inteiro de Checkout no oeste:

| Peça (us-west-2, 1 dia) | Preço unitário | Fonte | 1× | 10× | $ 1× | $ 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação + chamadas) | $0.0000133334 por GB-s; $0.20 por milhão | AWSLambda · USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 60.750 GB-s + 75.000 chamadas | 607.500 GB-s + 750.000 | $0.83 | $8.25 |
| API Gateway HTTP | $1.00 por milhão | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 75.000 | 750.000 | $0.08 | $0.75 |
| Gravação na tabela global no oeste | $0.625 por milhão de rWRU | AmazonDynamoDB · USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 75.000 | 750.000 | $0.05 | $0.47 |
| Réplica de volta em Ohio | $0.625 por milhão de rWRU | AmazonDynamoDB · USE2-ReplWriteRequestUnits · SKU VJ86359NFUYV4P2J | 75.000 | 750.000 | $0.05 | $0.47 |
| Transferência Oregon → Ohio | $0.02 por GB | AWSDataTransfer · USW2-USE2-AWS-Out-Bytes · SKU 6NWTCSQZSRK6ZHTN | 0,07 GB | 0,72 GB | $0.00 | $0.01 |
| **Total de um dia no oeste** | | | | | **$1.01** | **$9.95** |

Isso é custo que **muda de região**, não custo novo: no dia do failover, Ohio deixa de pagar essas mesmas chamadas
de Lambda e API Gateway, e a replicação só troca de sentido. O extra real de um dia de failover fica perto de $0.
Não contei recibos (S3) e eventos (EventBridge) no oeste, porque a premissa é "só Checkout".

**3. Aviso: a (a) com t4g.small pode não caber nas 4 horas.** O preço supõe que a rodada de 10× termina em 240 min.
Mas o servidor de hoje (t4g.micro, `architecture/PRICES.md`) e o t4g.small têm os mesmos 2 vCPU; o small só tem mais
memória e base de CPU maior (20% contra 10%). Em modo unlimited os dois já podem usar 100% dos 2 vCPU, então, se a
rodada for limitada por CPU, o small pode levar as mesmas ~6 horas do brief (l.18) e **estourar o prazo das 22:00**.
Por isso a nota 1: uma máquina maior só ajuda se o programa de payouts usar vários núcleos ao mesmo tempo, o que
ninguém mediu ainda. O preço da (a) é barato; o risco dela é o prazo, não o dinheiro.

**4. Ponto aberto: o ledger na (c).** Só a tabela de pagamentos foi replicada (premissa aprovada). Num failover, o
Checkout no oeste grava o pagamento na réplica, mas o ledger fica só em Ohio: se Ohio estiver fora, a segunda
gravação de cada pagamento (ledger) não tem para onde ir, e pagamento e ledger podem ficar diferentes. Isso é uma
decisão de dinheiro (dona: Mei Chen, Payments; decisão final: Dana). Se a resposta for "o ledger também vira tabela
global", o custo extra estimado seria: gravações replicadas 2.408.100/mês em 1× (24.081.000 em 10×) × $0.625 por
milhão (SKU 3VHHM5XHVVVUCGAJ) = $1.51 ($15.05); armazenamento 27,56 GB (275,59 GB) × $0.25 (SKU UNCJFSHZ2ZQGDPJV)
= $6.89 ($68.90); transferência 2,30 GB (22,97 GB) × $0.02 (SKU H6CM7XJ9ZZ2JD2NZ) = $0.05 ($0.46). **Cerca de
$8.45/mês em 1× e $84.41/mês em 10×**; a (c) iria a ~$98.88 e ~$980.04, ainda dentro dos $3.000.

**5. O que ficou fora das premissas (não somado; para não esconder nada).**
- Armazenamento dos recibos no S3: no bucket de hoje cada recibo tem ~2,2 KB (857.512 bytes / 376 objetos,
  `architecture/PRICES.md`); 12 meses seriam ~57 GB em 1× (~573 GB em 10×) × $0.023 por GB-mês (AmazonS3 ·
  USE2-TimedStorage-ByteHrs · SKU YPGKVRB2EKTVDJDT) ≈ $1.32 ($13.19).
- Execuções da CloudFront Function `novapay-rewrite`, se rodar em toda requisição: 4.500.000 (45.000.000) × $0.10
  por milhão (AmazonCloudFront · Executions-CloudFrontFunctions, faixa paga · SKU QAZUUEJG8GARJCET) = $0.45 ($4.50).
- Logs guardados ($0.03 por GB-mês, AmazonCloudWatch · USE2-TimedStorage-ByteHrs · SKU X7X4WD4A95NDR9U5): depende da
  retenção. Com retenção infinita (como a `api` hoje), cresce ~1,37 GB por mês em 1× (~13,7 GB em 10×), ou seja,
  +$0.04 (+$0.41) a cada mês que passa.
- As leituras dos payouts foram contadas como 1 RRU por item (o caso mais caro). Um Query que lê itens em sequência
  custaria menos (até 4 itens de 1 KB por RRU).

## Como calculei

Dinheiro em `Decimal` e em centavos (POLICY.md seção 4); cada linha arredondada para o centavo e somada.
- Lambda `api`: (pagamentos + reembolsos) × 0,25 GB × 3,24 s × $0.0000133334. 1×: 2.263.500 × 0,81 = 1.833.435 GB-s
  → $24.45; 10×: 18.334.350 GB-s → $244.46. Chamadas: × $0.0000002.
- CloudFront dados: pagamentos × 102.400 bytes / 2^30 × $0.085. 1×: 214,58 GB → $18.24; 10×: 2.145,77 GB (abaixo de
  10 TB, mesma faixa) → $182.39.
- DynamoDB armazenamento: gravações do mês × 12 × 1.024 bytes / 2^30 × $0.25. 1×: 57.794.400 itens → 55,12 GB →
  $13.78; 10×: 551,17 GB → $137.79.
- EC2 (a): horas × $0.0168; créditos: horas de rodada × 1,6 vCPU × $0.04 (1×: 17,5 × 1,6 = 28 → $1.12; 10×: 120 ×
  1,6 = 192 → $7.68). Limite superior: os minutos ociosos de cada noite poderiam pagar uma parte pequena.
- Métrica (a): horas ligadas / 730 × $0.30 + horas × 12 chamadas × $0.00001 (1×: $0.0144 + $0.0042; 10×: $0.0565 +
  $0.0165).
- Base: segredo $0.40 + 4 alarmes $0.40 + verificador (Lambda $0.0586, Scheduler $0.0086, LIST $0.0864, logs
  $0.0022), quantidades de `architecture/PRICES.md` (15/12/2026).
