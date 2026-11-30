---
status: ativo
unidade: Rede
atualizado: 2026-11-30
tags:
  - projeto
---

# BI de metas (API Trinks)

Assistente/BI que consulta dados das clínicas (faturamento, agendamentos) via API do Trinks.

## Onde está
- Já tem acesso à API e usa um MCP próprio do Trinks ("servidor do trink")

## Custo do BI por clínica
R$ 500 por parcela, 3 parcelas, em cada uma das 5 clínicas (R$ 1.500 por clínica, R$ 7.500 na rede). Lançado no Trinks em 2026-11-30 como despesa "Não pago", vencimento dia 10, descrição "BI - parcela X/3".

| Clínica | Categoria no Trinks | Vencimentos |
|---|---|---|
| Brusque | Marketing/Publicidade | 10/12/2026, 10/01/2027, 10/02/2027 |
| Guabiruba | Marketing/Publicidade | idem |
| Itajaí | Marketing e midias sociais (Despesas Fixas) | idem |
| Balneário Camboriú | Manutenção | idem |
| Blumenau | Manutenção | idem |

- 2026-11-30: decidiu lançar em Manutenção em BC e Blumenau, porque lá só existe "Marketing ADS" (verba de anúncio) e isso distorceria o [[Calculadora de ROI]]
- Pra somar o custo do BI por clínica, filtrar lançamentos com descrição "BI - parcela" (categorias diferentes entre clínicas)
- A API do Trinks não cria lançamento recorrente, por isso são 15 lançamentos avulsos

## Próximo
- [ ] Dashboard de metas por clínica com visão geral, atualizado 2x/dia
- [ ] Decidir: projeto do Claude ou direto no Claude Code

## Usa em
[[Metas da rede]] · [[BC - Diagnóstico financeiro]] · [[Calculadora de ROI]]
