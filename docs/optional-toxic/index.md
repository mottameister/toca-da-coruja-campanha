---
title: "Clube dos Tóxicos — opcionais"
---

**Candidata 2.1.0-alpha.1:** conteúdo implementado no pacote de teste. Batalhas no Minecraft, aparição dos NPCs e diálogos ainda precisam de validação. Não é anúncio de uma versão publicada.

Nove encontros opcionais inspirados no ranking do Wolfey. Fazem parte da série `tdc`, sem derrotas ou séries anteriores exigidas e sem bloquear a jornada até o Campeão Motta. São repetíveis e não iniciam batalha ao avistar o jogador. Os limites de nível e demais regras da instância RCT continuam valendo.

Os núcleos e a ordem das jogadas vêm do [vídeo do Wolfey](https://www.youtube.com/watch?v=621lrISdNi8). Os times de quatro Pokémon, suporte, níveis, EVs, itens e personagens são recriações para a campanha; não são importações de equipes completas fornecidas por ele. Os NPCs usam a aparência padrão do RCT.

| Ranking | Treinador e plano | Nível |
|---|---|---|
| #10 | [Eco, o Imitador: Imprison + Transform](/optional-toxic/imprison) | 35 |
| #9 | [Dora, a Fiscal da Folga: Entrainment Trap](/optional-toxic/truant) | 45 |
| #8 | [Hugo, o Tudo ou Nada: No Guard + OHKO](/optional-toxic/ohko) | 65 |
| #7 | [Norma, a Padronizadora: Normalize Trap](/optional-toxic/normalize) | 60 |
| #6 | [Brisa, a Inalcançável: Drifblim: Minimize + Baton Pass](/optional-toxic/batonpass) | 50 |
| #5 | [Bis, o Repetidor: Encore + Disable Trap](/optional-toxic/encore) | 55 |
| #4 | [Cascalho, o Sem Vez: Rock Slide em dupla](/optional-toxic/rockslide) | 30 |
| #2 | [Breu, o Alquimista: Muk de Alola + Smeargle](/optional-toxic/moody) | 70 |
| #1 | [Clara, a Inabalável: Chansey + Shuckle](/optional-toxic/guardsplit) | 75 |

## E o Dive Cats?

O terceiro colocado, aos [24:27](https://www.youtube.com/watch?v=621lrISdNi8&t=1467s), depende de Assist chamar Dive com prioridade e dos itens Lagging Tail/Full Incense atrasarem o retorno. Essa interação é da geração 5 e foi corrigida depois. O carregador de treinadores RCT consultado aceita os formatos predefinidos da geração 9. Por isso **Dive Cats não foi ativado como um décimo treinador**: repetir Dive em regras modernas não recria a estratégia. Um encontro retrô exigiria suporte separado e testes próprios, sem alterar as regras de toda a campanha.

## Como enfrentar

Use a candidata 2.1 no servidor e nos clientes, com Cobblemon 1.8.4, RCT API 0.16.2, RCT Mod 0.19.2 e Mega Showdown 1.4 compatíveis. Ela substitui o JAR da campanha anterior: não carregue duas cópias do mesmo mod. A candidata também preserva os requisitos da campanha base, incluindo ZA Mega. Os encontros usam o sistema normal de NPCs do RCT; ainda não foram posicionados no mundo do servidor.

## Comportamento da IA

A IA acompanha o histórico público do combate, os alvos aliados e os golpes legais. Ela não altera sorte, dano, precisão, chance de flinch ou boosts de Moody. Pode tentar um golpe e ser impedida pelas regras normais. Se uma ação do plano estiver indisponível ou o núcleo for desmontado, usa a IA nativa do RCT. Esta implementação cobre as combinações centrais descritas nas fichas; não reproduz toda decisão situacional ou variante citada no vídeo.
