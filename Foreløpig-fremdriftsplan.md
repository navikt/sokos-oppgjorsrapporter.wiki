Vi jobber i første omgang primært med å få på plass "Oppgjørsrapport arbeidsgiver - refusjoner fra Nav" (tidligere kjent
som "K27").

Etterhvert vil vi også legge til støtte for oppgjørsrapportene "Trekkhendelser" (tidligere kjent som "T12") og
"Trekkoppgjør kreditor" (tidligere kjent som "T14").

### Lansering for test

I perioden frem mot jul 2025 jobbes det med å gjøre APIet klart for testing.

* API-dokumentasjon vil bli lagt ut ca. 1. desember 2025
* Det vil ca. 17. desember 2025 bli gitt beskjed på Slack (i kanalen [#api-sykepenger-arbeidsgiver](https://nav-it.slack.com/archives/C08KWH7CSTW))
  når leverandører av lønns- og personalsystemer kan begynne å teste mot APIet (med systembruker-autentisering)

Når dokumentasjonen, og etterhvert også selve APIet, er lagt ut, vil Nav gjerne ha fortløpende tilbakemeldinger om
mangler/feil/svakheter/spørsmål man har rundt disse.  Jo tidligere man sier fra, jo bedre er sjansen for at vi rekker å
fikse ting før vi går i produksjon.  Tilbakemelding kan gis på Slack-kanalen nevnt over, eller til
[nav.ur.og.os@nav.no](mailto:nav.ur.og.os@nav.no).

### Pilot-produksjon

For "Oppgjørsrapport arbeidsgiver - refusjoner fra Nav" så ønsker vi å kunne ha utvalgte pilot-virksomheter i produksjon
på ny løsning før månedsskiftet februar/mars 2026.

* For pilot-virksomhetene vil "refusjon arbeidsgiver"-rapporter bli sjaltet fra å gå gjennom gammel løsning (som
  vedlegg til innboks-meldinger i Altinn 2) til ny løsning ca. 23. februar 2026
* Perioden med pilot-produksjon vil avsluttes senest 23. mars 2026

### Full produksjon

Når pilot-produksjons-perioden er over (senest 23. mars 2026), går den nye løsningen i full produksjon.

Siden Nav ikke vet hvilke virksomheter som er klare for å kun bruke den nye løsningen for å hente oppgjørsrapporter, og
hvilke som fortsatt er avhengig av integrasjon mot den gamle løsningen, vil den gamle løsningen også fortsette [ut mai
2026](https://samarbeid.digdir.no/altinn/altinn-ii-stenger-19-juni-2026-tjenester-ma-avvikles-senest-31-mai/3317).

Dette betyr at i en overgangsperiode vil **både nytt og gammelt system** sende ekvivalente rapporter til Altinn.
Siden Altinn i samme tidsrom vil gjøre [automatisk
migrering](https://docs.altinn.studio/nb/correspondence/transition/data-migration/) av meldinger mellom Altinn 2- og
Altinn 3-innboksene, vil sluttbrukere dermed ende opp med å få 2 Altinn-meldinger per rapport.

Etter 31. mai 2026 vil ikke den gamle løsningen kunne sende meldinger til Altinn 2 lenger.  Senest da må altså lønns-
og personalsystemer være klare til å kunne få tak i rapportene via Altinn 3 og vårt nye API.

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
