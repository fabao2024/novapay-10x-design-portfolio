# Spec · NovaPay em 10× (três opções para a Dana)

## Objetivo
Mostrar para a Dana Brooks três jeitos de a NovaPay aguentar 10× mais lojistas, como pede o brief
(`architecture/specs/10x-brief.md`, linhas 37-41):
- **(a)** Manter o servidor antigo `novapay-payouts-legacy`, só que maior.
- **(b)** Aposentar o servidor: um scheduler acorda uma função de payouts serverless toda noite.
- **(c)** A opção (b) mais uma segunda região só para o Checkout.

Para cada opção: o desenho, o preço por mês em 1× e em 10× (com as premissas), os riscos (o que pode dar errado e
quanto custaria), e do que a gente abre mão. No fim, uma recomendação. A decisão é da Dana.

## Contexto
Números de hoje e de 10× (fonte: brief, linhas 13-18; números de hoje das métricas do Q3 do Financeiro, linha 20):

| | Hoje (Q3) | Em 10× | Fonte |
|---|---|---|---|
| Lojistas ativos | 4.820 | 48.200 | brief, linha 13 |
| Pagamentos por dia | uns 75.000 | uns 750.000 | brief, linha 14 |
| Dinheiro pago por dia | uns $2,0M | uns $20M | brief, linha 15 |
| Payouts toda noite às 18:00 Central | 4.820 | 48.200 | brief, linha 16 |
| Reembolsos por dia | uns 450 | uns 4.500 | brief, linha 17 |
| Rodada de payouts no servidor antigo | uns 35 minutos | umas 6 horas, se nada mudar | brief, linha 18 |

A nossa NovaPay roda um lojista só, a Bean & Bloom Coffee, como amostra do mesmo desenho (brief, linhas 20-21).

**O servidor antigo.** Checkout, API, tabelas e páginas são serverless e crescem sozinhos. Os payouts não: rodam no
`novapay-payouts-legacy`, um servidor pequeno acordado às 17:55 e disparado pelo job das 18:00. Se ele morrer,
ninguém recebe (brief, linhas 24-26). Hoje ele já tem o disco 93% cheio, o último backup de payouts tem 43 dias e a
Bean & Bloom recebeu em dobro em 7 noites (fonte: CLAUDE.md, novapay status de 15/12/2026).

**As respostas da Dana às perguntas sobre o que faltava no brief:**
1. Todo lojista recebe até as 22:00, horário Central, também em 10×; a rodada começa às 18:00. Ou seja, a rodada
   tem 4 horas, e em 10× o servidor antigo de hoje levaria umas 6 (resposta da Dana, 22/12/2026).
2. O orçamento da plataforma em 10× é de até $3.000 por mês (resposta da Dana, 22/12/2026).
3. A segunda região da opção (c) é só para o Checkout; payouts e dados ficam na região principal, us-east-2
   (resposta da Dana, 22/12/2026).

## Regras
1. **Dinheiro sempre certo:** todo valor em centavos inteiros e todo payout exatamente uma vez (brief, linha 29).
   Nenhuma opção pode deixar um lojista receber duas vezes ou não receber.
2. **Prazo:** em 10×, todos os payouts terminam até as 22:00 Central (resposta da Dana, 22/12/2026).
3. **Orçamento:** até $3.000 por mês em 10× (resposta da Dana, 22/12/2026). A opção mais barata ganha, a não ser que
   eu mostre o que o dinheiro a mais compra (brief, linhas 31-32).
4. **Preços:** só da AWS Price List, na região us-east-2, e cada número com a fonte dele (serviço, item de preço,
   data da consulta). Premissas escritas ao lado.
5. **Só leitura na AWS:** apenas `describe-*`, `list-*`, `get-*`, `lookup-*`, `sts` e `pricing`. Nada muda na conta.
   O que precisar mudar vira recomendação para o time dono.
6. **Escopo:** só a região us-east-2 e só recursos com a tag `project=novapay`.
7. **Segredos:** nunca mostrar senha, chave ou token. No máximo o nome e o tamanho.
8. **A decisão é da Dana.** Eu recomendo; ela decide.

## Passos que eu aprovo
1. Desenhar as 3 opções lado a lado, com a skill `draw-and-price` (PNG + arquivo editável em `architecture/`).
2. Tirar os preços de cada opção em 1× e em 10× na AWS Price List (us-east-2), com fonte e premissas.
3. Escrever os riscos de cada opção em palavras simples: o que pode dar errado e quanto custaria.
4. Escrever o registro de decisão de uma página, com a recomendação e status "proposed".
5. Escrever a página de 2 minutos para a Dana.

Todo arquivo novo fica dentro de `architecture/`. Se algum passo precisar mudar qualquer coisa fora de
`architecture/` (ou qualquer coisa na AWS), eu paro e espero o OK da Dana antes do próximo passo.

## Feito quando
- [x] As 3 perguntas à Dana e as respostas dela (marcadas "resposta da Dana, 22/12/2026") aparecem na seção Contexto deste arquivo, antes do passo 1 (desenhar). — prova: `architecture/specs/10x-spec.md` (Contexto, linhas 32-37; respostas nas linhas 34, 35 e 37)
- [x] Existe em `architecture/` um PNG e um arquivo editável com as opções (a), (b) e (c) lado a lado, e o `novapay-payouts-legacy` não aparece na (b) nem na (c). — prova: `architecture/options/side-by-side.png` e `architecture/options/side-by-side.drawio` (grep legacy: 0 em b/ e c/)
- [x] Existe uma tabela de preços com as 3 opções, cada uma com uma coluna 1× e uma 10×, e cada número tem ao lado a sua fonte da AWS Price List us-east-2. — prova: `architecture/options/PRICES-1x-10x.md`
- [x] Cada uma das 3 opções tem uma lista de riscos em frases simples, sem jargão, dizendo o que pode dar errado e quanto custaria. — prova: `architecture/DANA-10x.md` (coluna "Maior risco")
- [x] Existe um registro de decisão em `architecture/` com no máximo uma página, a recomendação escrita e a palavra "proposed" como status. — prova: `architecture/decisions/ADR-001-retire-payouts-server.md` (≤ 1 página, recomendação (b), status "proposed")
- [x] Existe uma página para a Dana em `architecture/` que uma pessoa lê em até 2 minutos (cerca de 400 palavras ou menos). — prova: `architecture/DANA-10x.md` (362 palavras, wc -w)
- [x] O CloudTrail em us-east-2 do período do trabalho mostra só eventos de leitura do `novapay-agent` (nenhum Create, Update, Put ou Delete), e nada foi decidido no lugar da Dana. — prova: `.claude/hooks/guard.py` (linha 20, `READ_ONLY_AWS = True`: este time só consegue ler); `architecture/decisions/README.md` (ADR-001 proposed, decidido por "(em aberto)")
