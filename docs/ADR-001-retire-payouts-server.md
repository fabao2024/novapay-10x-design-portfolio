# ADR-001: Aposentar o servidor antigo de payouts

**Data:** 22/12/2026 · **Autor:** arquiteto (Arquitetura & Liderança) · **Quem decide:** Dana Brooks, CTO

## Contexto
Em 10× serão 48.200 lojistas e 48.200 payouts por noite, que precisam terminar entre 18:00 e 22:00 Central (`specs/10x-brief.md` l.13-16; `specs/10x-spec.md` l.21, l.33-34).
O servidor antigo `novapay-payouts-legacy` levaria umas 6 horas e é ponto único de falha: se ele morrer, ninguém recebe (`specs/10x-brief.md` l.18, l.24-26; `specs/10x-spec.md` l.23, l.27-29).

## Opções
- **(a)** Manter o servidor antigo, só que maior (t4g.small): **$85.07/mês em 1×** e **$824.32/mês em 10×** (`options/PRICES-1x-10x.md` l.70).
- **(b)** Aposentar o servidor; um scheduler acorda uma função de payouts serverless toda noite: **$82.54/mês em 1×** e **$816.77/mês em 10×** (`options/PRICES-1x-10x.md` l.96).
- **(c)** A (b) mais uma segunda região (us-west-2) só para o Checkout: **$90.43/mês em 1×** e **$895.63/mês em 10×** (`options/PRICES-1x-10x.md` l.126).

## Recomendação
Recomendo a **opção (b)**, a recomendação do arquiteto que fez o trabalho. Por quê:
- **É a mais barata em 10×:** $816.77/mês, $7.55 a menos que a (a) (`options/PRICES-1x-10x.md` l.96, l.140-141).
- **Cabe no prazo:** a função divide os 48.200 payouts em lotes que rodam em paralelo, em vez de uma máquina
  só levando ~6 h (`specs/10x-brief.md` l.18).
- **Acaba o ponto único de falha:** não existe mais uma máquina da qual todo mundo depende para receber.
- **Somem com o servidor os riscos R1, R2, R6, R7 e R10** do desenho atual (`options/b/diagram.py` l.5-6).
- **Dentro do orçamento:** $816.77 de até $3.000/mês, sobram $2,183.23 (`options/PRICES-1x-10x.md` l.135; `specs/10x-spec.md` l.35).

A decisão é da Dana.

## Do que a gente abre mão
- **Sem segunda região para o Checkout:** se us-east-2 tiver um dia ruim, os lojistas param de receber pagamentos.
  A (c) daria isso por +$78.86/mês em 10× (`options/PRICES-1x-10x.md` l.141).
- **Trabalho de reescrita:** o job de payouts vira uma função Lambda em lotes, que precisa ser escrita e testada.
- **Sem máquina para "entrar e olhar":** perdemos o controle direto de um servidor; tudo passa por logs e métricas.
- **Limite de 15 minutos por execução da Lambda:** obriga a dividir a rodada em lotes pequenos e controlar cada um.

## Riscos
- **Payout em dobro ou faltando na nova função:** cada payout tem que sair exatamente uma vez, mesmo se um lote
  repetir (idempotência). É dinheiro: aprova **Mei Chen**.
- **Migração e corte do servidor:** desligar o servidor antigo na noite certa, sem perder nem repetir a rodada,
  e com alarmes que avisem se a função falhar. Aprova **Priya Raman**.
- **Apagar o LEGACY_TOKEN:** o token do servidor antigo tem que ser apagado quando ele sair. Aprovam **Mei Chen** e
  **Sam Okafor**.
- **Backup ainda vazio (R4):** a (b) não resolve isso; o bucket de backups continua sem cópias até alguém cuidar.
- **Uma região só:** tudo continua em us-east-2; um problema na região para pagamentos e payouts.

## Status
proposed
