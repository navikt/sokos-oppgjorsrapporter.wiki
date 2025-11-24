## Fremdriftsplan

Vi jobber i første omgang primært med å få på plass oppgjørsrapporten "refusjon arbeidsgiver" (tidligere kjent som "K27").  Etterhvert vil vi også legge til støtte for oppgjørsrapportene som i dag heter "T12" og "T14" - med nye navn.

### Lansering for test

I perioden frem mot jul 2025 jobbes det med å gjøre APIet klart for testing.

* API-dokumentasjon vil bli lagt ut ca. 1. desember 2025
* Det vil ca. 17. desember 2025 bli gitt beskjed på Slack (i kanalen [#api-sykepenger-arbeidsgiver](https://nav-it.slack.com/archives/C08KWH7CSTW)) når leverandører av lønns- og personalsystemer kan begynne å teste mot APIet (med systembruker-autentisering)

Når dokumentasjonen, og etterhvert også selve APIet, er lagt ut, vil Nav gjerne ha fortløpende tilbakemeldinger om mangler/feil/svakheter/spørsmål man har rundt disse.  Jo tidligere man sier fra, jo bedre er sjansen for at vi rekker å fikse ting før vi går i produksjon.  Tilbakemelding kan gis på Slack-kanalen nevnt over.

### Pilot-produksjon

For oppgjørsrapporten "refusjon arbeidsgiver" (tidligere kjent som "K27") så ønsker vi å kunne ha utvalgte pilot-virksomheter i produksjon på ny løsning før månedsskiftet februar/mars 2026.

* For pilot-virksomhetene vil "refusjon arbeidsgiver"-rapporter bli sjaltet fra å gå gjennom gammel løsning (som vedlegg til innboks-meldinger i Altinn 2) til ny løsning ca. 23. februar 2026
* Perioden med pilot-produksjon vil avsluttes senest 23. mars 2026

### Full produksjon

Når pilot-produksjons-perioden er over, går den nye løsningen i full produksjon.  Dette betyr at lønns- og personalsystemer må være klare til å kunne få tak i rapportene via Altinn 3 og vårt nye API før påske - senest 23. mars 2026.