> [!NOTE]
> Opprinnelig hadde Altinn annonsert at tjenestene som Navs gamle oppgjørsrapport-løsning bruker for å sende ut
> oppgjørsrapporter, ikke ville kunne ta imot meldinger etter 31. mai 2026.
> Den 16. april 2026 kom det [kontrabeskjed](https://nav-it.slack.com/archives/C08KWH7CSTW/p1776321364316749) som bl.a.
> omfatter en av oppgjørsrapport-tjenestene:
> 
> **Oppgjørsrapport arbeidsgiver - refusjoner fra Nav (tidligere kalt K27)** vil få utvidet perioden med
> parallell-drift, slik at gammel løsning kommer til å sende ut den typen oppgjørsrapporter frem til og med
> **15. juni 2026 kl. 12.00**.

```mermaid
gantt
    title Flytte Navs Oppgjørsrapporter fra Altinn 2 -> 3
    dateFormat DD.MM.YYYY
    todayMarker off
    section Dagens Altinn 2-baserte løsning
        Kjører as-is                                                                         : done, 01.08.2025, until t12switch
        Sending av rapport-grunnlag for T12 flyttes til ny løsning (2026-05-18)              : done, milestone, t12switch, 18.05.2026, 0d
        Kjører as-is, kun K27 og T14                                                         : done, after t12switch, until t14stop
        Altinn 2-tjenestene for mottak av T14 og T12 skrus av (2026-05-31)                   : done, milestone, t14stop, 31.05.2026, 2d
        Kjører as-is, kun K27                                                                : done, after t14stop, until nomorealtinn2
        Kan ikke motta nye oppgjørsrapporter fordi Altinn 2 "Correspondence"-APIet skrus av (2026-06-15)  : done, milestone, nomorealtinn2, 15.06.2026, 2d
    section Parallell-drift av ny og gammel løsning
        Begge løsninger genererer rapporter, men kun gammel sender melding til Altinn        : done, after pilotstart, until prodstart
        Begge løsninger genererer og varsler om rapporter                                    : done, after prodstart, until nomorealtinn2
    section Ny Altinn 3-basert løsning
        Definere API                                                                         : done, 01.08.2025, until devapilive
        API-dok og fremdriftsplan annonsert (2025-11-28)                                     : done, milestone, 28.11.2025, 0d
        API live i dev (2025-12-17)                                                          : done, milestone, devapilive, 17.12.2025, 0d
        API tilgjengelig for testing i dev                                                   : after devapilive, 01.08.2026
        Start pilot-produksjon (2026-02-26)                                                  : done, milestone, pilotstart, 26.02.2026, 0d
        Pilot-produksjon - genererer ref-arbg, kun pilot-deltakere får varsel i Altinn       : done, pilot, after pilotstart, until prodstart
        Pilot-produksjon - genererer trekk-kred, kun pilot-deltakere får varsel i Altinn     : done, 19.03.2026, until prodstart
        Start ordinær produksjon (2026-03-23)                                                : done, milestone, prodstart, 23.03.2026, 0d
        API tilgjengelig i produksjon                                                        : after prodstart, 01.08.2026
        Produksjon for kun ref-arbg + trekk-kred                                             : done, after prodstart, until t12switch
        Flytter T12 fra gammel løsning til trekk-hend i ny løsning (2026-05-18)              : done, milestone, after t12switch, 0d
        Full produksjon for alle rapport-typer                                               : after t12switch, 01.08.2026
```

Det ble i første omgang jobbet med å få på plass "Oppgjørsrapport arbeidsgiver - refusjoner fra Nav" (tidligere kjent
som "K27") og "Trekkoppgjør fra Nav" (tidligere kjent som "T14").

Etter at disse er satt i produksjon (parallelt med gammel løsning, se lenger ned), har det også blitt jobbet med å få
lagt til støtte for oppgjørsrapportene "Trekkhendelser - tilbakemelding fra Nav" (tidligere kjent som "T12").  Det er
nå besluttet at "Trekkhendelser"-rapportene vil bli flyttet fra gammelt til nytt system på mandag 18. mai 2026.

### Lansering for test

I perioden frem mot jul 2025 ble det jobbet med å gjøre APIet klart for testing.

* Første versjon av API-dokumentasjon ble publisert 28. november 2025
* Den 17. desember 2025 ble det annonsert på Slack (i kanalen
  [#api-sykepenger-arbeidsgiver](https://nav-it.slack.com/archives/C08KWH7CSTW)) at leverandører av lønns- og
  personalsystemer kunne begynne å teste mot APIet (med systembruker-autentisering)

Nav vil gjerne ha tilbakemeldinger om mangler/feil/svakheter/spørsmål man har rundt dokumentasjon og API.  Jo tidligere
man sier fra, jo bedre er sjansen for at vi rekker å fikse ting.  Tilbakemelding kan gis på Slack-kanalen nevnt over,
eller til [nav.ur.og.os@nav.no](mailto:nav.ur.og.os@nav.no).

### Pilot-produksjon

For "Oppgjørsrapport arbeidsgiver - refusjoner fra Nav" startet pilot-produksjon på ny løsning fra 26. februar 2026.
Fra 19. mars ble også "Trekkoppgjør fra Nav" med i piloten.

I perioden med pilot-produksjon genererte den nye løsningen rapporter for alle virksomheter, men sendte kun varsel til
Altinn for de virksomhetene som deltar i piloten.

Gammel løsning fortsatte å kjøre som før, slik at pilot-deltakerne fikk to varsler om "samme" rapport i Altinn.

Perioden med pilot-produksjon ble avsluttet 23. mars 2026.

### Full produksjon

Etter perioden med pilot-produksjon (altså fra 23. mars 2026), gikk den nye løsningen i produksjon.

Ved start av produksjonsperioden hadde ikke ny løsning støtte for å kunne generere oppgjørsrapporter av typen
"Trekkhendelser - tilbakemelding fra Nav" (tidligere kjent som "T12").  Støtte for dette ble så laget før den gamle
løsningen slutter å virke (altså før 31. mai 2026).

> [!IMPORTANT]
> For "Trekkhendelser"-rapporter planlegges det **ikke** å kjøre ny og gammel løsning i parallell.

Siden Nav ikke vet hvilke virksomheter som er klare for å kun bruke den nye løsningen for å hente oppgjørsrapporter, og
hvilke som fortsatt er avhengig av integrasjon mot den gamle løsningen, vil den gamle løsningen også fortsette [ut mai
2026](https://samarbeid.digdir.no/altinn/altinn-ii-stenger-19-juni-2026-tjenester-ma-avvikles-senest-31-mai/3317).

Dette betyr at i en overgangsperiode vil **både nytt og gammelt system** sende ekvivalente rapporter til Altinn.
Siden Altinn i samme tidsrom vil gjøre [automatisk
migrering](https://docs.altinn.studio/nb/correspondence/transition/data-migration/) av meldinger mellom Altinn 2- og
Altinn 3-innboksene, vil sluttbrukere dermed ende opp med å få 2 Altinn-meldinger per rapport.

Etter 31. mai 2026 vil ikke den gamle løsningen kunne sende meldinger til Altinn 2 lenger.  Senest da må altså
automatiserte løsninger som lønns- og personalsystemer være klare til å kunne få tak i rapportene via Altinn 3 og vårt
nye API.

#### Sluttbrukersystem: overgang fra gammelt til nytt system

Når et sluttbrukersystem er klart for å flytte integrasjonen for (noen av) sine sluttbrukere over på nytt system, må
de sikre at oppgjørsrapporter som allerede er prosessert via integrasjonen mot det gamle systemet, ikke også blir
prosessert via integrasjonen mot det nye systemet.

Siden rapportene i det gamle og det nye systemet ikke har noen felles identifikator man kan basere seg på, og systemene
ikke nødvendigvis genererer rapporter i samme tempo/rekkefølge, kan det være lurt å legge en slik overgang til et
tidspunkt der det er lite dynamikk i systemene.

For "Oppgjørsrapport arbeidsgiver - refusjoner fra Nav" (tidligere kjent som "K27") så vil de aller, aller fleste
rapportene genereres i dagene etter et månedsskifte.  Det kan derfor være lurt å legge overgangen utenom disse dagene.

Det er også slik at det gamle systemet i all hovedsak genererer nye rapporter på kveldstid.  Det kan derfor være lurt å
legge overgangen i normal arbeidstid.

En mulig strategi for en slik overgang kan være:

1. Stopp sluttbrukersystemets oppgjørsrapport-integrasjon mot Altinn 2
2. Vent en liten stund, for å være sikker på at alle rapporter som er prosessert via Altinn 2 også har dukket opp i Navs
   nye oppgjørsrapport-system
3. Hent ut oversikt over hvilke rapporter som finnes i Navs nye oppgjørsrapport-system
4. Identifiser hvilke av rapportene fra oversikten som svarer til rapporter som allerede er prosessert via Altinn 2, og
   konfigurer sluttbrukersystemet slik at det ver at disse rapport-IDene ikke skal reprosesseres via nytt system
5. Start sluttbrukersystemets integrasjon mot Navs nye oppgjørsrapport-system
