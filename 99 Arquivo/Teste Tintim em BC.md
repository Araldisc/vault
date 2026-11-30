---
status: cancelado
unidade: BC
atualizado: 2026-11-27
tags:
  - projeto
---

# Teste Tintim em BC (atribuição de leads)

> **Cancelado: o Tintim foi substituído pelo NeoHug.** A centralização dos leads aconteceu: todos chegam no número exclusivo da [[Clô (NeoHug)]]. Nota mantida só como histórico.

Unidade: [[Balneário Camboriú]] · Área: [[Meta Ads]] · [[Google Ads]]

## Objetivo
Saber quem veio do Meta Ads e quem veio do Google Ads, e se possível quem fechou. Tem que ser automático: as recepcionistas não marcam manualmente (sempre esquecem).

## Decidido
- Ferramenta: **Tintim**. Teste começa por BC antes de espalhar pras 5 unidades.

## Hipóteses
- O gargalo maior talvez seja **tempo de resposta**, não origem do anúncio (BC: ~60 mensagens pra ~2 retornos)

## Em avaliação
- [ ] Centralizar entrada de leads de anúncio de todas as clínicas num único WhatsApp (Tintim cobra por número). Nas franqueadas envolve contrato/governança.

## Contexto
- WhatsApp de BC roda pelo NeoHug, sem API Oficial (antes era API Oficial via ManyChat)
- Em Brusque já tentou fluxo automático com passagem pra recepção: não deu certo, a mensagem ficava como lida e a recepção não via o lead

## Longo prazo
Ferramenta própria de atribuição com Claude Code, cruzando origem de campanha com faturamento real via API do Trinks → [[Calculadora de ROI]]
