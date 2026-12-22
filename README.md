🇧🇷 **Português** · 🇺🇸 [English](en/README.md)

# NovaPay — Três Arquiteturas para Crescer 10× e Modelo de Custos na AWS conduzidos com Agentes de IA

![capa](capa.png)

**Papel:** Cloud Architect

Projeto prático baseado em um cenário real de fintech: três opções de arquitetura para uma plataforma de pagamentos,
implantada na minha própria conta AWS, crescer dez vezes, projetadas e com preço calculado dirigindo um time de agentes
de IA (Claude Code).

| (a) Manter o servidor legado, maior | (b) Aposentar: pagamentos serverless | (c) (b) + uma segunda região |
|---|---|---|
| ![a](design-a.png) | ![b](design-b.png) | ![c](design-c.png) |

## O problema
A CTO (a stakeholder neste cenário) esperava dez vezes mais lojistas e pediu opções com preço, num brief de uma página.
Todo repasse aos lojistas dependia de um único servidor legado: o núcleo serverless cresce sozinho, esse servidor não.

## O que eu fiz
- Transformei o brief da CTO numa spec no repositório, fiz o agente devolver as perguntas em aberto e escrevi
  checagens de "pronto quando" que eu conseguia conferir.
- Fiz de "leia o brief primeiro" uma regra do time no `CLAUDE.md`.
- Dirigi o agente `cloud-architect` para projetar e desenhar três opções como código, lado a lado, somente leitura.
- Dirigi o agente `cost-analyst` para colocar preço em cada opção no tamanho de hoje e em 10× com a AWS Price List,
  cada preço unitário com a fonte e cada premissa escrita; questionei um número e conferi eu mesmo.
- Escrevi um registro de decisão (ADR, status "proposed") e uma recomendação de uma página para a CTO.
- Transformei o procedimento numa skill reutilizável, a `/design-option`, e provei que ela se repete numa quarta opção.

## Resultados
| Opção | $/mês em 1× | $/mês em 10× | Do que abre mão |
|---|---|---|---|
| (a) Manter o servidor legado, maior | $85.07 | $824.32 | Continua sendo um ponto único de falha, e a rodada pode não terminar até as 22:00 |
| (b) Aposentar: pagamentos serverless | $82.54 | $816.77 | Sem segunda região; o job de repasses precisa ser reescrito em lotes e testado |
| (c) (b) + uma segunda região | $90.43 | $895.63 | Mais custo e complexidade; o ledger não é replicado na segunda região |

Estimativas com preço cheio da AWS Price List (us-east-2; segunda região em us-west-2), sobre as premissas
documentadas em [PRICES-1x-10x.md](docs/PRICES-1x-10x.md). Não são gasto real. Orçamento do cenário em 10×: $3.000/mês.

![gráfico de custo](cost-chart.png)

- **Recomendação:** aposentar o servidor legado (opção b), registrada num [ADR](docs/ADR-001-retire-payouts-server.md)
  com o que a gente abre mão; a decisão continua com a CTO.
- **Uma skill reutilizável:** a [`/design-option`](docs/design-option-SKILL.md) projeta, desenha, coloca preço em 1× e
  10× e acrescenta uma opção nova ao registro de decisão, do mesmo jeito toda vez. Na quarta opção, (d), a plataforma
  inteira em duas regiões, ela chegou a $112.43 em 1× e $1,112.10 em 10× ([detalhes](docs/PRICES-d.md)).

## Evidências
| O que mostra | Documento |
|---|---|
| A spec e o "pronto quando" | [10x-spec.md](docs/10x-spec.md) |
| Os três designs lado a lado | [side-by-side.png](side-by-side.png) |
| A tabela de preços em 1× e 10× | [PRICES-1x-10x.md](docs/PRICES-1x-10x.md) |
| O registro de decisão | [ADR-001](docs/ADR-001-retire-payouts-server.md) · [lista de decisões](docs/decisions.md) |
| A página única para a CTO | [DANA-10x.md](docs/DANA-10x.md) |
| A skill | [design-option-SKILL.md](docs/design-option-SKILL.md) |

## Como funciona
![arquitetura da solução](arquitetura.png)

1. O brief da CTO mora no repositório como uma spec, com checagens de "pronto quando".
2. Os agentes leem o brief primeiro (uma regra no `CLAUDE.md`), projetam, desenham e colocam preço, somente leitura.
3. Eu reviso cada plano, questiono os números e aprovo.
4. O registro de decisão e a página única vão para a CTO; o procedimento fica salvo como uma skill.

## O que eu aprendi
- Um brief escrito vira checagens de sim ou não, e perguntar o que falta (o prazo das 22:00 e o orçamento) muda o desenho.
- Preço em 1× e 10× mostra onde o dinheiro está: o tráfego de pagamentos pesa quase tudo, e a escolha entre as opções
  é mais sobre risco e prazo do que sobre custo.
- Transformar o procedimento numa skill faz a opção seguinte sair no mesmo formato, com premissas aprovadas antes do preço.

## Tecnologias
AWS (Lambda, API Gateway, DynamoDB, EventBridge Scheduler, CloudFront, EC2, Price List) · Python `diagrams` ·
skills do Claude Code · agentes de IA · Git/GitHub

---
Fabio Pettian · [LinkedIn](https://www.linkedin.com/in/fabiopettian-ai)

Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).
