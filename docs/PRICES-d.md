# Quanto custa a opção (d) em 1× e em 10×

**Data:** 22/12/2026 · **Região:** us-east-2 (US East (Ohio)) para tudo o que já existe; us-west-2 (US West (Oregon))
só para as peças da segunda região · **Para:** Dana Brooks, CTO, e Rachel Kim, CFO · **Autor:** cost-analyst
(Arquitetura & Liderança)

**Opção (d):** a (c) mais a NovaPay inteira na segunda região (us-west-2), com os payouts também, em espera
(desenho: `architecture/options/d/diagram.py`, `novapay-d.png`). A resposta 3 da Dana ("segunda região só para o
Checkout", spec l.36-37) vale para a (c), não para a (d).

**Preço cheio, sem cota gratuita e sem créditos.** Preços do **AWS Price List** (`aws pricing get-products`, endpoint
us-east-1, só leitura), consultados em 22/12/2026. As linhas que já existiam vêm de
`architecture/options/PRICES-1x-10x.md` (tabela da (c), linhas 102-125), com a linha citada. As linhas novas foram
consultadas hoje com filtro `usagetype` da região (prefixo `USE2-` ou `USW2-`). As faixas grátis do catálogo (25 GB do
DynamoDB, 14 milhões do Scheduler) foram ignoradas.

**Premissas (aprovadas pelo usuário, 22/12/2026):**
- **1×:** 4.820 lojistas, 75.000 pagamentos/dia (2.250.000/mês), 4.820 payouts/noite (144.600/mês), 450
  reembolsos/dia (13.500/mês). **10×:** tudo × 10 (brief l.13-17; spec l.18-22). Mês = 30 dias; peças fixas = 730 h.
  Prazo 22:00 Central; orçamento até $3.000/mês em 10× (spec l.33-35 e l.42-43). Sem servidor (0 h).
- **Base:** tudo da (c) em us-east-2, com as mesmas premissas e preços de `PRICES-1x-10x.md` (l.17-36).
  **Sem contar duas vezes:** a (c) já tinha a réplica da tabela de pagamentos no oeste (l.106, l.111, l.116) e
  Lambda/API Gateway do oeste a $0 (l.123). Essas 4 linhas **saem** e são trocadas pelas linhas da (d) abaixo, que
  cobrem as 4 tabelas. Sem elas, a base é exatamente o total da (b): $90.43 − $6.44 − $1.41 − $0.04 − $0.00 = $82.54
  (1×) e $895.63 − $64.37 − $14.06 − $0.43 − $0.00 = $816.77 (10×) (PRICES-1x-10x.md l.96).
- **us-west-2 em espera (0% do tráfego):** API Gateway, Lambda `api`, Lambda de payouts, CloudFront do oeste e
  EventBridge a $0/mês. O agendador de payouts do oeste fica **desligado** (0 chamadas). Um dia de failover está à
  parte, na nota 1 (não soma).
- **4 tabelas globais (pagamentos, ledger, payouts, reembolsos):** 1 gravação replicada em us-west-2 por gravação em
  us-east-2 (itens ≤ 1 KB = 1 rWRU): 1× 4.500.000 (pagamentos: 2 por pagamento) + 289.200 (payouts: 2 por payout) +
  27.000 (reembolsos: 2 por reembolso) = **4.816.200**; 10× **48.162.000**. Transferência entre regiões ~1 KB por
  gravação replicada. Armazenamento das réplicas: 12 meses × ~1 KB por item, igual à principal (55,12 GB em 1×,
  551,17 GB em 10×; PRICES-1x-10x.md l.104).
- **S3 (recibos replicados):** 1 PUT replicado por recibo em us-west-2 (2.250.000 / 22.500.000 por mês);
  transferência ~1 KB por recibo. Armazenamento da réplica com a premissa do arquivo para recibos (nota 5, l.184-186):
  ~2,2 KB por recibo (857.512 bytes / 376 objetos) × 12 meses. Bucket de páginas replicado: ~$0 (o site tem menos de
  0,001 GB, `architecture/PRICES.md` l.30, e só muda em deploy).
- **Alarmes novos:** 4 alarmes de atraso de replicação (um por tabela). Ficam em **us-east-2**, porque a métrica
  `ReplicationLatency` de Ohio para Oregon é publicada na região de origem (dimensão `ReceivingRegion=us-west-2`).
  O preço é o mesmo em us-west-2 ($0.10, SKU SJTFAZNHSW2WVZB2).
- Unidades: GB = 2^30 bytes, KB = 1.024 bytes. Cada linha arredondada para o centavo; o total é a soma das linhas
  (POLICY.md seção 4). Quantidades no padrão brasileiro; dólares como $X.XX.
- Tudo é **estimativa** a partir dessas premissas, não gasto real (o Cost Explorer não foi consultado).

## Opção (d): a (c) + a NovaPay inteira em us-west-2, com os payouts (em espera)

| Peça | Preço unitário | Fonte (código do serviço e filtro, SKU) | Qtd 1× | Qtd 10× | $/mês 1× | $/mês 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação, 256 MB arm64), Ohio | $0.0000133334 por GB-s | AWSLambda · usagetype=USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA (PRICES-1x-10x.md l.102) | 1.833.435 GB-s | 18.334.350 GB-s | $24.45 | $244.46 |
| CloudFront (dados para a internet) | $0.085 por GB (primeiros 10 TB) | AmazonCloudFront · usagetype=US-DataTransfer-Out-Bytes, location=United States · SKU GV2WFGX37Q9PDSHF (l.103) | 214,58 GB | 2.145,77 GB | $18.24 | $182.39 |
| DynamoDB (armazenamento, 12 meses), Ohio | $0.25 por GB-mês | AmazonDynamoDB · usagetype=USE2-TimedStorage-ByteHrs (faixa paga) · SKU GAHPNMT39TQ47AGG (l.104) | 55,12 GB | 551,17 GB | $13.78 | $137.79 |
| **Réplicas das 4 tabelas em us-west-2 (armazenamento, 12 meses)** | $0.25 por GB-mês | AmazonDynamoDB · usagetype=USW2-TimedStorage-ByteHrs (faixa paga, acima de 25 GB) · SKU UNCJFSHZ2ZQGDPJV | 55,12 GB (4.816.200 × 12 × 1 KB) | 551,17 GB (48.162.000 × 12 × 1 KB) | $13.78 | $137.79 |
| S3 (PUT de recibos), Ohio | $0.005 por 1.000 PUT | AmazonS3 · usagetype=USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 (l.105) | 2.250.000 | 22.500.000 | $11.25 | $112.50 |
| **S3: PUT replicado de recibos em us-west-2** | $0.005 por 1.000 PUT | AmazonS3 · usagetype=USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6 | 2.250.000 | 22.500.000 | $11.25 | $112.50 |
| CloudFront (requisições HTTPS) | $0.0100 por 10.000 | AmazonCloudFront · usagetype=US-Requests-Tier2-HTTPS · SKU NPFD6SEH9MXS8M4J (l.107) | 4.500.000 | 45.000.000 | $4.50 | $45.00 |
| DynamoDB (gravações on-demand), Ohio | $0.625 por milhão de WRU | AmazonDynamoDB · usagetype=USE2-WriteRequestUnits · SKU GGQSXTNTRBHRVS56 (l.108) | 4.816.200 | 48.162.000 | $3.01 | $30.10 |
| **Gravações replicadas em us-west-2 (4 tabelas)** | $0.625 por milhão de rWRU | AmazonDynamoDB · usagetype=USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 4.816.200 | 48.162.000 | $3.01 | $30.10 |
| API Gateway HTTP (requisições), Ohio | $1.00 por milhão (primeiros 300 M) | AmazonApiGateway · usagetype=USE2-ApiGatewayHttpRequest · SKU 9R977R3Z4DEQKWJB (l.109) | 2.263.500 | 22.635.000 | $2.26 | $22.64 |
| EventBridge (eventos), Ohio | $1.00 por milhão | AWSEvents · usagetype=USE2-Event-64K-Chunks, operation=PutEvents · SKU PYVWTDMRVZCDCY4Z (l.110) | 2.250.000 | 22.500.000 | $2.25 | $22.50 |
| **S3: armazenamento da réplica dos recibos em us-west-2 (12 meses)** | $0.023 por GB-mês (primeiros 50 TB) | AmazonS3 · usagetype=USW2-TimedStorage-ByteHrs · SKU Z3FQZG73HYSPVABR | 57,35 GB (2.250.000 × 12 × ~2,2 KB) | 573,48 GB | $1.32 | $13.19 |
| CloudWatch Logs (gravação), Ohio | $0.50 por GB | AmazonCloudWatch · usagetype=USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 (l.112) | 1,37 GB | 13,70 GB | $0.69 | $6.85 |
| Lambda `api` (chamadas), Ohio | $0.20 por milhão | AWSLambda · usagetype=USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.113) | 2.263.500 | 22.635.000 | $0.45 | $4.53 |
| Lambda de payouts (computação, 512 MB arm64), Ohio | $0.0000133334 por GB-s | AWSLambda · USE2-Lambda-GB-Second-ARM (Tier-1) · SKU CHGDQQ3YSPF93CBA (l.114) | 31.812 GB-s | 318.120 GB-s | $0.42 | $4.24 |
| DynamoDB (leituras dos payouts), Ohio | $0.125 por milhão de RRU | AmazonDynamoDB · usagetype=USE2-ReadRequestUnits · SKU SGMZJPDKSWXTY4VE (l.115) | 2.250.000 | 22.500.000 | $0.28 | $2.81 |
| **Transferência Ohio → Oregon (replicação das 4 tabelas)** | $0.02 por GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 4,59 GB (4.816.200 × 1 KB) | 45,93 GB | $0.09 | $0.92 |
| **Transferência Ohio → Oregon (replicação dos recibos)** | $0.02 por GB | AWSDataTransfer · usagetype=USE2-USW2-AWS-Out-Bytes · SKU H6CM7XJ9ZZ2JD2NZ | 2,15 GB (2.250.000 × 1 KB) | 21,46 GB | $0.04 | $0.43 |
| Alarmes das 4 tabelas (base), Ohio | $0.10 por alarme-mês | AmazonCloudWatch · usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA (l.117) | 4 | 4 | $0.40 | $0.40 |
| **Alarmes de atraso de replicação (1 por tabela), Ohio** | $0.10 por alarme-mês | AmazonCloudWatch · usagetype=USE2-CW:AlarmMonitorUsage · SKU 28VSMYRVQXUWCTMA | 4 | 4 | $0.40 | $0.40 |
| Segredo `novapay-agent-key` (base) | $0.40 por segredo-mês | AWSSecretsManager · usagetype=USE2-AWSSecretsManager-Secrets · SKU HHK3AZN6HN5CFDJM (l.118) | 1 | 1 | $0.40 | $0.40 |
| Verificador /status: LIST no S3 (base) | $0.005 por 1.000 LIST | AmazonS3 · USE2-Requests-Tier1 · SKU GJKK9PMSTKPNGZS9 (l.119) | 17.280 | 17.280 | $0.09 | $0.09 |
| Verificador /status: Lambda `novapay-status` (base) | $0.0000133334 por GB-s + $0.20 por milhão | AWSLambda · USE2-Lambda-GB-Second-ARM · SKU CHGDQQ3YSPF93CBA; USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.120) | 4.263,5 GB-s + 8.640 chamadas | igual | $0.06 | $0.06 |
| Verificador /status: Scheduler a cada 5 min (base) | $1.00 por milhão | AWSEvents · usagetype=USE2-ScheduledInvocation (faixa paga) · SKU 534HQFPF6VT4G9Y5 (l.121) | 8.640 | 8.640 | $0.01 | $0.01 |
| Lambda de payouts (chamadas, lotes de 1.000), Ohio | $0.20 por milhão | AWSLambda · USE2-Request-ARM · SKU DMJPKNDPVRPMG2E7 (l.122) | 150 | 1.470 | $0.00 | $0.00 |
| Verificador /status: logs (base) | $0.50 por GB | AmazonCloudWatch · USE2-DataProcessing-Bytes · SKU 5T6Z6V26DSR7SZ49 (l.124) | 0,0044 GB | 0,0044 GB | $0.00 | $0.00 |
| Scheduler que acorda a função de payouts, Ohio | $1.00 por milhão | AWSEvents · USE2-ScheduledInvocation · SKU 534HQFPF6VT4G9Y5 (l.125) | 30 | 30 | $0.00 | $0.00 |
| **us-west-2 em espera: Lambda `api` e Lambda de payouts** | $0.0000133334 por GB-s + $0.20 por milhão | AWSLambda · USW2-Lambda-GB-Second-ARM (Tier-1) · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 em espera: API Gateway HTTP** | $1.00 por milhão (primeiros 300 M) | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 em espera: CloudFront do oeste** | os mesmos da CloudFront acima (área United States) | AmazonCloudFront · SKU GV2WFGX37Q9PDSHF; SKU NPFD6SEH9MXS8M4J | 0 | 0 | $0.00 | $0.00 |
| **us-west-2 em espera: EventBridge (eventos)** | $1.00 por milhão | AWSEvents · USW2-Event-64K-Chunks, operation=PutEvents · SKU U8RE4E3YZBFWE22W | 0 | 0 | $0.00 | $0.00 |
| **us-west-2: Scheduler de payouts (DESLIGADO)** | $1.00 por milhão (faixa paga) | AWSEvents · USW2-ScheduledInvocation · SKU QNGCFAB5SW8AUQEB | 0 | 0 | $0.00 | $0.00 |
| **us-west-2: réplica do bucket de páginas** | $0.005 por 1.000 PUT; $0.023 por GB-mês | AmazonS3 · USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6; USW2-TimedStorage-ByteHrs · SKU Z3FQZG73HYSPVABR | < 0,001 GB; PUT só em deploy | igual | $0.00 | $0.00 |
| **Total (d)** | | | | | **$112.43** | **$1,112.10** |

Linhas em **negrito** = peças novas da (d). As demais são da (c), linha citada.

**Conferência da soma (depois de escrever):** base sem a réplica da (c) $82.54 + novas ($13.78 + $11.25 + $3.01 +
$1.32 + $0.09 + $0.04 + $0.40 = $29.89) = **$112.43** em 1×. Em 10×: $816.77 + ($137.79 + $112.50 + $30.10 + $13.19 +
$0.92 + $0.43 + $0.40 = $295.33) = **$1,112.10**. Somando as 33 linhas uma a uma, dá o mesmo.

**Cabe nos $3.000 em 10×?** **Sim.** $1,112.10 por mês, sobram **$1,887.90** (spec l.42-43).

**Comparação com a (c)** ($90.43 / $895.63, PRICES-1x-10x.md l.126): a (d) custa **+$22.00/mês em 1×** (+24%) e
**+$216.47/mês em 10×** (+24%). Quase todo o extra é ter uma segunda cópia de todos os dados: a réplica das 4 tabelas
guardadas por 12 meses ($137.79 em 10×, contra $64.37 da réplica só de pagamentos na (c)) e um PUT replicado por
recibo no S3 ($112.50 em 10×).

**O que pesa:** o custo segue o número de pagamentos. Em 10×, a peça mais cara continua sendo o tempo da Lambda
`api` ($244.46); a segunda região em espera não custa nada em computação, mas custa por guardar e copiar cada dado
duas vezes (DynamoDB e recibos: $295.33 dos $1,112.10).

## Notas

**1. Um dia de failover da (d) (não entra no total).** Um dia inteiro da NovaPay no oeste, com a rodada de payouts
lá (preços us-west-2, mesmo perfil das premissas):

| Peça (us-west-2, 1 dia) | Preço unitário | Fonte | 1× | 10× | $ 1× | $ 10× |
|---|---|---|---|---|---|---|
| Lambda `api` (computação + chamadas) | $0.0000133334 por GB-s; $0.20 por milhão | AWSLambda · USW2-Lambda-GB-Second-ARM · SKU T3BEHFG5V4TZDT76; USW2-Request-ARM · SKU 6SKZPR8753NAAQ4W | 61.114,5 GB-s + 75.450 chamadas | 611.145 GB-s + 754.500 | $0.83 | $8.30 |
| S3 PUT de recibos | $0.005 por 1.000 | AmazonS3 · USW2-Requests-Tier1 · SKU D4PMUVH6F64HK2D6 | 75.000 | 750.000 | $0.38 | $3.75 |
| Gravações na tabela global no oeste | $0.625 por milhão de rWRU | AmazonDynamoDB · USW2-ReplWriteRequestUnits · SKU 3VHHM5XHVVVUCGAJ | 160.540 | 1.605.400 | $0.10 | $1.00 |
| Réplica de volta em Ohio (quando voltar) | $0.625 por milhão de rWRU | AmazonDynamoDB · USE2-ReplWriteRequestUnits · SKU VJ86359NFUYV4P2J | 160.540 | 1.605.400 | $0.10 | $1.00 |
| API Gateway HTTP | $1.00 por milhão | AmazonApiGateway · USW2-ApiGatewayHttpRequest · SKU 3SQQ3927Z9JFR3Z7 | 75.450 | 754.500 | $0.08 | $0.75 |
| EventBridge (eventos) | $1.00 por milhão | AWSEvents · USW2-Event-64K-Chunks · SKU U8RE4E3YZBFWE22W | 75.000 | 750.000 | $0.08 | $0.75 |
| CloudWatch Logs | $0.50 por GB | AmazonCloudWatch · USW2-DataProcessing-Bytes · SKU CWY7X4MZ4F3MP5SD | 0,05 GB | 0,46 GB | $0.02 | $0.23 |
| Lambda de payouts (1 rodada) | $0.0000133334 por GB-s; $0.20 por milhão | AWSLambda · SKU T3BEHFG5V4TZDT76; SKU 6SKZPR8753NAAQ4W | 1.060,4 GB-s + 5 | 10.604 GB-s + 49 | $0.01 | $0.14 |
| Leituras dos payouts | $0.125 por milhão de RRU | AmazonDynamoDB · USW2-ReadRequestUnits · SKU K6UMRY3TVDVCBP56 | 75.000 | 750.000 | $0.01 | $0.09 |
| Transferência Oregon → Ohio | $0.02 por GB | AWSDataTransfer · USW2-USE2-AWS-Out-Bytes · SKU 6NWTCSQZSRK6ZHTN | 0,15 GB | 1,53 GB | $0.00 | $0.03 |
| **Total de um dia no oeste** | | | | | **$1.61** | **$16.04** |

Quase tudo isso é custo que **muda de região**: no dia do failover, Ohio deixa de pagar as mesmas chamadas. O extra
real de um dia de failover fica perto de $0. A replicação de recibos de volta para Ohio não foi contada (centavos).

**2. Fora do total (para não esconder nada).**
- Armazenamento dos recibos no bucket principal de Ohio: continua fora, como na (c) (PRICES-1x-10x.md l.184-186):
  ~$1.32 (1×) / ~$13.19 (10×). A réplica do oeste entrou na tabela, como pedido.
- A replicação do S3 exige versionamento nos dois buckets: versões antigas guardadas custam a mais se os recibos
  forem sobrescritos (a premissa é que não são).
- Tabelas globais: em alguns modos de cobrança a AWS cobra também a gravação de Ohio como rWRU. Como o preço é igual
  ($0.625 por milhão nas duas, SKU GGQSXTNTRBHRVS56 e VJ86359NFUYV4P2J), o total não muda.
- A CloudFront Function e os logs guardados seguem a nota 5 de PRICES-1x-10x.md (l.187-191).

## Riscos

| Risco | O que pode dar errado (em palavras simples) | Quanto custaria (fonte e conta) | Quem aprova a correção (POLICY.md seção 6) |
|---|---|---|---|
| **R11 payout em dobro** (o maior) | O agendador do oeste é ligado enquanto Ohio ainda está vivo (ou Ohio volta sozinho), e as duas regiões rodam a rodada das 18:00. Cada lojista recebe duas vezes. É o mesmo erro do R1 de hoje (2 crons, 7 noites em dobro), só que em escala. | $20M pagos por dia em 10× (brief l.15) ÷ 48.200 lojistas = **~$415 por lojista**; uma rodada repetida = **até ~$20M a recuperar** em 10× (~$2M em 1×, brief l.15). | Mei Chen (toca em dinheiro: payouts e ledger); a trava no agendador é infra: Luis Ortega |
| **Réplica atrasada ou conflito de gravação (ledger diferente nas duas regiões)** | A cópia para o oeste leva em geral cerca de 1 segundo, mas pode atrasar. Se Ohio cair, as últimas gravações podem não ter chegado no oeste; se as duas regiões gravarem o mesmo item, vale a última gravação e a outra some sem aviso. O ledger do oeste pode ficar diferente do de Ohio, e o payout calculado por ele sai errado. | Exemplo (estimativa): em 10× o valor médio é $20M ÷ 750.000 = ~$26.67 por pagamento (brief l.14-15) e passam ~8,7 pagamentos por segundo em média; cada minuto de atraso = ~520 pagamentos = **~$13.900** fora do ledger do oeste. Os alarmes de atraso ($0.40/mês, tabela acima) avisam, se tiverem a quem avisar (R8). | Mei Chen (ledger é dinheiro); a decisão de arquitetura (quem grava onde): Dana Brooks |
| **Failover manual mal feito** | A troca para o oeste é à mão: alguém precisa desligar Ohio, ligar o agendador do oeste e virar o CloudFront. Se ligar antes de desligar Ohio, vira o R11; se esquecer de ligar, ninguém recebe até as 22:00. | Esquecer = 48.200 payouts atrasados, ~$20M (brief l.15-16) fora do prazo da spec (l.33-34); ligar cedo demais = R11 (~$20M). | Priya Raman (operação e plantão, o roteiro de failover); Mei Chen pela parte do dinheiro |
| **R3, R5, R9 copiados para o oeste** | Se a segunda região for uma cópia exata, os problemas vão junto: **R3** recibos públicos em dois buckets; **R5** sem PITR: uma exclusão em Ohio é copiada para o oeste em ~1 s, então a réplica **não é backup**; **R9** API do oeste sem login nem limite. | R3: hoje 504 recibos expostos (ARCHITECTURE.md l.32); em 10× seriam 22,5 M recibos novos por mês em cada região. R5: hoje $5,139.60 em risco (ARCHITECTURE.md l.34). Corrigir o R5 nas duas regiões custa: PITR $0.20 por GB-mês (AmazonDynamoDB · USE2-TimedPITRStorage-ByteHrs · SKU SU36MES57K2M6EHQ; USW2-TimedPITRStorage-ByteHrs · SKU UKQHCFER4QFSMKMD) × 55,12 GB = $11.02 por região em 1× ($22.04 nas duas); × 551,17 GB = $110.23 por região em 10× (**$220.46** nas duas). A (d) iria a ~$1,332.56 em 10×, ainda dentro dos $3.000. R3 e R9 se corrigem sem custo mensal relevante. | R3 e R9: Sam Okafor (público e acesso); R5: Luis Ortega (infra como código) e Rachel Kim (custo mensal novo) |
| **Custo e complexidade em dobro** | Duas regiões para manter iguais: cada deploy, cada correção e cada alarme precisa ir para as duas. Uma esquecida fica diferente e só se descobre no dia do failover. | +$22.00/mês em 1× e **+$216.47/mês em 10×** sobre a (c) (tabela acima; PRICES-1x-10x.md l.126); a parte "dobrada" de armazenar e copiar dados é $295.33/mês em 10×. O trabalho a mais da equipe não está nesse número. | Rachel Kim (custo mensal); Dana Brooks (decisão de arquitetura) |

**Maior risco: R11, payout em dobro se as duas regiões rodarem a rodada.** Custa até ~$20M numa noite de 10× (~$415
por lojista), enquanto a (d) inteira custa $1,112.10 por mês. Antes de ligar qualquer coisa no oeste, a rodada precisa
de uma trava única "este payout já foi pago" que valha para as duas regiões (regra 1 da spec, l.40-41).
