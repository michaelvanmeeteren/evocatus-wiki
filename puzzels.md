---
layout: default
title: "Puzzels"
---

# Puzzels in de overworld

Tien puzzels op het land van Aletheia (hoofdstuk I). Ze worden allemaal met de harpoen opgelost. Code: `scripts/puzzles.gd`; test: `--state=puzzles`.

## Soorten

- **Sterrenbeeld**: een meetsteen met een stele waarop het teken van een baas staat, en palen met kristallen. Vanaf de meetsteen gezien staan sommige palen precies waar de sterren van het teken staan; drie palen zijn geen ster. Haak de sterren aan, elke nieuwe vast aan een die al brandt. Een verkeerde paal dooft alles.
- **Licht en schaduw**: een stenen vloer van 6 bij 6 vakken. Een zonnesteen werpt een straal, spiegels draaien bij elke ruk een achtste slag, kratten in de weg houden het licht tegen (schaduw). Breng de straal naar de ontvanger. De grijze paal zet de vloer terug.
- **Kratten**: haak een krat en dash weg; hij glijdt naar je toe tot hij ergens tegen stoot. Elk gemarkeerd vak wil een krat. Grijze paal = terug.
- **Ophaalbrug**: een loopbrug staat rechtop boven het gat in het aquaduct; haak het uiteinde en trek hem neer.

![Het sterrenbeeld van de Ram brandt](img/pz_horn_lit.png)

*Het sterrenbeeld van de Ram is opgelost: SEAL RELEASED.*

## De tien

| Puzzel | Soort | Waar | Opent |
| --- | --- | --- | --- |
| horn | sterrenbeeld (Ram) | west van de belegeringsplaats | poorten van The Battering Horn |
| scales | sterrenbeeld (Weegschaal) | oost van de hal van de balans | poorten van The Even Hand |
| tides | sterrenbeeld (Vissen) | west van de verdronken tempel | poorten van The Two Tides |
| shell | licht | oost van de getijdenvlakte | poorten van The Moon Shell |
| cliff | licht | west van de kloof | poorten van The Cliff Goat |
| reap | kratten | west van het dode veld | poorten van The Harvest Maiden |
| colossus | kratten | noordoost van de gevallen kolos | een schim over de eerste Evocatus |
| waystation | licht | noord van het westelijke erf | een schim over Relay en wie er vóór jou kwamen |
| spire | licht | zuidwest van de spits | drie haakringen tot op de spitstop |
| span | ophaalbrug | gat in het aquaduct | de brug: oversteken zonder luchtdash |

![De ophaalbrug over het aquaduct](img/pz_span_down.png)

*De ophaalbrug ligt over het gat in het aquaduct.*

## Regels

- De poorten van de zes late bazen zijn dicht en hangen vol kettingen tot hun puzzel is opgelost (of de baas al verslagen is). Wie toch over de muur klimt, maakt de baas wakker.
- RELAY legt elke soort één keer uit als je in de buurt komt, en meldt een vergrendelde poort.
- De save onthoudt welke puzzels klaar zijn en hoe de spiegels en kratten stonden.

## Geheimen en vrije puzzels

Een tweede laag, losjes naar Breath of the Wild: kleine dingen die in de wereld zitten, met echte natuurkunde en vaak meer dan één oplossing. Code: `scripts/wilds.gd`; test: `--state=wilds`.

- **Natuurkunde**: kratten en keien zijn echte lichamen. Haak en ruk ze naar je toe, of duw ze door er tegenaan te lopen. Ver weg (meer dan 150 m) slapen ze.
- **28 geheimen** verspreid over Aletheia, elk met een scherf als beloning: een ring om door te trekken, iets wat vastgeworteld is, een uitkijkpost, een scherf hoog boven je, iets om om te draaien, een kei om te laten vallen, een zwevend stofje. Ze worden geplaatst op vrije, vlakke plekken.
- **Scherven**: elke vijf scherven geven 4% meer harpoenbereik. De save onthoudt ze (`shards`, `wilds`).
- **Drie grote puzzels**, elk op meerdere manieren op te lossen: een brosse muur (breekt met genoeg vaart: een kei, een slinger of jezelf), een zuil op een plateau (omtrekken en hij wordt een helling) en een lift op drukplaten (gewicht: kratten, keien, of jij telt voor 2).
- **Vier puzzelkamers** ver buiten de wereld, te bereiken via deuren in hutjes. I: van ring naar ring trekken over platforms. II: genoeg gewicht op de lift. III: een kei in een sok rollen zodat een brug rijst. IV: een muur breken met slinger of kei. Elke kamer eindigt bij een kist met drie scherven en een ring naar buiten.
- Sommige haakringen (`far_only`) zijn alleen van verder dan 5,5 m te pakken, zodat je niet aan de vorige blijft hangen.

![De omgetrokken zuil als helling](img/wd_column.png)

*De zuil is van het plateau getrokken en ligt nu als helling.*

![Puzzelkamer I](img/wd_cell1.png)

*Puzzelkamer I: van ring naar ring.*
