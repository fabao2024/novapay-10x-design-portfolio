---
name: design-option
description: 'Desenha, precifica e registra uma opção de desenho nova para a NovaPay, a partir do brief e da spec em architecture/specs/. Use numa opção de desenho nova, em perguntas como "como ficaria X e quanto custaria?", ou com /design-option.'
---

# Uma opção de desenho nova

Regras que valem em todos os passos:
- **Só leitura na AWS.** Só `describe-*`, `list-*`, `get-*`, `lookup-*` e `pricing`, sempre na região da nossa
  NovaPay (`us-east-2`). O guard (`.claude/hooks/guard.py`, `READ_ONLY_AWS = True`) barra o resto.
- **A decisão é da Dana.** Nunca escreva "accepted": todo registro de decisão nasce e fica como "proposed".
- Todo valor em dólar tem a fonte (arquivo e linha, ou código do serviço e filtro da AWS Price List).
- Nunca mostre segredos.

## 1. Ler o brief e a spec
Leia `architecture/specs/` (o brief e a spec), o `CLAUDE.md` do repo e o desenho atual (`architecture/diagram.py`).
Anote os números de 1x e de 10x, o prazo, o orçamento e o que a opção nova precisa cumprir, com arquivo e linha.

## 2. Perguntar o que falta
Liste no máximo 3 perguntas, uma frase cada, sobre o que o desenho precisa e o brief deixa em aberto. Pare e espere
as respostas. Se a spec já responde, diga isso em uma linha e siga.

## 3. Desenhar com a skill draw-and-price
Siga a skill `draw-and-price`, seção 2. Parta de uma cópia de `architecture/diagram.py`, com os mesmos ícones e o
mesmo estilo, em `architecture/options/<opção>/diagram.py`. Gere o PNG e a cópia em draw.io na mesma pasta, olhe a
imagem e confira que as peças que saem não aparecem e as que entram aparecem.

## 4. Premissas, depois esperar o OK
Antes de qualquer preço, liste as premissas de 1x e de 10x (lojistas, pagamentos por dia, horas ligadas de cada
servidor, região e o que mais mexer na conta), cada uma com a fonte. Não coloque preço ainda. Termine com a linha:

OK pra precificar?

E espere o OK.

## 5. Colocar preço em 1x e 10x
Com as premissas aprovadas, tire os preços da AWS Price List na região da nossa NovaPay. Escreva uma tabela com uma
linha por peça (preço unitário, fonte, quantidade e preço por mês em 1x e em 10x) e o total. Some de novo depois de
escrever. Diga se cabe no orçamento da spec.

## 6. Riscos
Liste os riscos da opção em palavras simples, sem jargão: o que pode dar errado, quanto custaria (com a fonte) e
quem aprova a correção (tabela "Who approves what" do `POLICY.md`).

## 7. Uma linha no registro de decisão, status proposed
Acrescente a opção em `architecture/decisions/README.md` (| ADR | Título | Status | Decidido por |), com status
"proposed" e decidido por "(em aberto)". Se ela pede um ADR novo, use o próximo número (`ADR-<nnn>`). Nunca escreva
"accepted".

## A resposta
Responda exatamente com estas 6 linhas, e nada antes ou depois delas:

```
Opção: <a opção>
Desenho: <o arquivo PNG>
Preço em 1x: $<por mês>
Preço em 10x: $<por mês>
Maior risco: <em poucas palavras>
Linha do ADR: ADR-<nnn> proposed
```
