---
atualizado: 2026-11-30
tags:
  - area
  - operacao
aliases:
  - Clô
  - Sofia
  - agente WhatsApp
---
# Clô (agente de WhatsApp, NeoHug)

> Antes se chamava **Sofia** e atendia só Brusque. Hoje é a **Clô, central de atendimento de leads de todas as 5 unidades**.
> Fonte: config do agente no NeoHug (última alteração em 26/11/2026). Pra ver o prompt completo, pede pro Claude puxar do NeoHug.

## Status
- **Ativa**, motor de agendamento (agenda e marca direto no Trinks)
- Número: "Numero Markeing", **exclusivo dela**. Todos os leads de anúncio de todas as unidades chegam nele
- Atende **só clientes novos** na prática, porque o número só recebe lead (cliente da casa fala com o WhatsApp da unidade)
- Unidades ligadas: [[Brusque]], [[Guabiruba]], [[Blumenau]], [[Itajaí]], [[Balneário Camboriú]]
- Atende 24h (sem horário configurado)

## Como ela trabalha (resumo do prompt)
- **Objetivo:** entender a queixa, definir a unidade e deixar o horário marcado no sistema
- **Unidade:** usa a do cadastro/agendamento; senão a cidade que a cliente citar; senão pergunta. Nunca mistura unidades
- **Horários:** manda até 3 horários reais já na resposta, sem perguntar dia/período antes. Vê só os próximos **15 dias**; depois disso passa pra equipe
- **Avaliação gratuita:** ~30 min, só seg a qui. Se a queixa já é clara, tenta converter direto em tratamento; se a cliente insistir, marca a avaliação
- **Preço:** podologia sempre "a partir de"; manicure/pedicure/gel/blindagem valor exato. Achou caro: 1 tentativa só, sem pressão
- **Cadastro:** acha pelo telefone. Cliente nova: só pede nome completo depois de aceitar o horário. Nunca CPF, nascimento ou cartão
- **Texto:** 20 a 50 palavras, no máximo 1 emoji, sem negrito, lista, travessão ou hífen

## Roteamento (queixa → serviço no Trinks)
| Queixa | Serviço |
|---|---|
| Criança até 7 anos | Tratamento infantil grau 1 |
| Unha encravada | Onicocriptose grau 1 |
| Micose, fungo, frieira, pé de atleta | Podologia: Protocolo de Regeneração |
| 2+ queixas / rotina | Podologia completa |
| Calo ou fissura | Calosidade/fissura grau 1 |
| Olho de peixe / verruga plantar | Sessão avulsa VP leve |
| Manicure, pedicure, gel, blindagem | Serviço correspondente, se a unidade oferece |
| Esporão, calcanhar, joanete, outros, dúvida | Podologia: Avaliação |

Grau: sempre o 1 ou o mais leve, e nunca fala de grau com a cliente.

## Quando passa pra equipe (não vende nem agenda)
- Cliente **em tratamento** (retorno, curativo, "minha podóloga", foto pra acompanhar)
- **Diabética com sinal de alarme** (ferida que não fecha, pus, pé escuro/roxo, inchado e quente, febre)
- Reclamação, pedido pra falar com pessoa, recado pra profissional
- Assunto fora do pé: curso, vaga, parceria, fornecedor, franquia, cobrança, NF, boleto
- Produtos/cosméticos (equipe passa opções e valores)
- Data além de 15 dias ou falha da agenda 2 vezes
- Queixa em unha da **mão**

## Configurações
| Item | Valor |
|---|---|
| Pausa quando humano responde | Sim, 10 min |
| Responde se a equipe não responder | **Ligado** (confirmado pelo João em 27/11; a leitura da API do NeoHug mostrou "desligado", então vale conferir na tela) |
| Follow-up de conversa parada | Sim: após 30 min, intervalo 180 min, até 3 msgs, teto 200/dia |
| Encaixe | Ligado |
| Só serviços visíveis ao cliente | Sim |
| Áudio / imagem | Transcreve áudio e analisa imagem |
| Palavra de parada | `#FIM` |
| Estilo | "caloroso", temperatura 0.4 |

## Mudanças em relação às decisões antigas (Sofia)
- Era só Brusque → agora são **todas as unidades**
- Micose: antes "agendar podologia" → agora o serviço é **Protocolo de Regeneração**
- Unha encravada: segue grau 1 (já resolvido pelo próprio prompt)
- "Só clientes novos" continua valendo: o número dela é só de leads. A regra do prompt de usar a unidade do cadastro cobre o caso de algum cliente antigo cair nesse número

## Custos e rateio por clínica
Proposta montada em 23/11/2026, a partir da tela de assinatura do NeoHug (5 unidades Trinks, 1 número de WhatsApp, 1 usuário). A franquia paga as ferramentas e repassa às clínicas.

| Item | Por clínica (com desconto) | Por clínica (sem desconto) | Franquia (com desconto) | Franquia (sem desconto) |
|---|---|---|---|---|
| NeoHug | R$ 114,60 | R$ 229,20 | R$ 573,00 | R$ 1.146,00 |
| Dashboard operacional | R$ 49,00 | R$ 98,00 | R$ 245,00 | R$ 490,00 |
| API | R$ 30,00 | R$ 30,00 | R$ 150,00 | R$ 150,00 |
| Gestão | R$ 120,00 | R$ 120,00 | sem custo | sem custo |
| **Total** | **R$ 313,60** | **R$ 477,20** | **R$ 968,00** | **R$ 1.786,00** |
| **Lucro da franquia** | | | **R$ 600,00** | **R$ 600,00** |

- Tabela NeoHug (preço cheio): base R$ 390 + R$ 189 por unidade extra + R$ 69 por número extra + R$ 19 por usuário extra. Hoje com 50% de desconto
- Dashboard operacional: R$ 490 cheio, R$ 245 com desconto
- Quando o desconto acabar: +R$ 163,60 por clínica e +R$ 818 na rede
- 2026-11-23: João definiu gestão a R$ 120 por clínica (vira lucro da franquia) e incluiu o Dashboard no rateio
- API: os R$ 30 por clínica são taxa fixa. Gasto real estimado (pelo Claude, a conferir na fatura do OpenRouter) de R$ 50 a 80 por mês na rede, então o lucro real fica um pouco acima de R$ 600
- Uso de IA em nov/2026 até dia 23: 12,85M tokens enviados, 118 mil gerados
- Em 23/11 a tela mostrava "Teste encerrado, acesso bloqueado" (teste de 32 dias)

## Log de correções
- 2026-11-26: última alteração da config no NeoHug
