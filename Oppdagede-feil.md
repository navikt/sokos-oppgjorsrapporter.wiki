Under listes, i revers-kronologisk rekkefølge, feil som har blitt oppdaget (og evt. fikset) i Navs nye oppgjørsrapport-løsning.

## Feil delsum per enhet per arkivsreferanse OG delsum per arkivreferanse i CSV for `trekk-kred` (tidl. T14) - fikset 2026-06-25

Den nye løsningen for oppgjørsrapporter har et mål om at CSV-formatet skal være likt CSV-filene som ble generert i gammel løsning - og der har rapporter av typen `trekk-kred` en delsum per enhet per arkivsreferanse OG en delsum per arkivsreferanse. 

I ny løsning ble rapporten generert feil ved at delsum per enhet og delsum per arkivsreferanse ble satt til å være lik totalsum. 

| Oppdaget   | Fikset     |
|------------|------------|
| 2026-06-15 | 2026-06-25 |

Fiksen vil ikke gjøre endringer på allerede genererte rapporter.


## Feil URL i Dialogporten-dialogers "API Action" - fikset 2026-05-08

En manglende konfigurasjons-setting gjorde at dialogene som ble opprettet i Dialogporten hadde feil URL i "API Action".  URLen for "GUI Action" (som brukes når noen aksesserer dialogen via Altinn sin innboks i en nettleser) var riktig.

| Oppdaget   | Fikset     |
|------------|------------|
| 2026-05-08 | 2026-05-08 |

Fiksen gjelder kun dialoger opprettet etter at fiksen kom i produksjon.  Det ser ut til å være teknisk mulig å oppdatere API-action-URLen på eksisterende dialoger, men det er ikke sikkert dette er ønskelig, både av hensyn til side-effektene dette vil ha for brukerne av ny løsning (ekstra event om oppdatert dialog, dialogen fremstår som oppdatert i Altinns innboks uten at den tingen som faktisk er oppdatert er synlig der) og med tanke på utviklings-kapasitet.

## Feil datoformat i CSV for `trekk-kred` (tidl. T14) - fikset 2026-04-21

Rapporter av typen `trekk-kred` ble først generert med datoer på formatet `2026-04-17`.  Den nye løsningen for oppgjørsrapporter har et mål om at CSV-formatet skal være likt CSV-filene som ble generert i gammel løsning - og der hadde disse datoene formatet `20260417`.

| Oppdaget   | Fikset     |
|------------|------------|
| 2026-04-17 | 2026-04-21 |

Fiksen vil ikke gjøre endringer på allerede genererte rapporter.

