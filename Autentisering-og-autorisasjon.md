## Systembruker

Lønns- og personalsystemer (eller "LPS") må bruke Altinn systembruker(e) for å aksessere oppgjørsrapporter-APIet på
vegne av kundene sine.

Under følger en tilpasset versjon av [Altinns
guide](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/) til hvordan "sluttbrukersystemer"
(som f.eks. lønns- og personalsystemer) kan gå frem for å opprette systembrukere.

Mye av strukturen her er lånt fra [tilsvarende
guide](https://github.com/navikt/sykepenger-im-lps-api/wiki/5.-Autentisering-og-autorisasjon) for Navs Sykepenge-API -
men med noe forskjell i f.eks. hvilke scopes som trengs.

### 1. Opprett Maskinporten-klient for LPSet

For å kunne registrere et "system" for LPSet i Altinns systemregister (se
[punkt 2](#2-registrer-lpset-i-altinns-systemregister)), må LPS-leverandøren først sørge for at det finnes en
Maskinporten-klient med nødvendige scopes knyttet til LPS-leverandørens virksomhet.
Dette gjøres typisk kun én gang per nye LPS.

I testmiljøet kan dette opprettes gjennom å logge inn på https://sjolvbetjening.test.samarbeid.digdir.no (velg "Med
syntetisk organisasjon", logg inn med din personlige BankID-bruker) og opprette en klient med de scopene man trenger.

> [!IMPORTANT]
> Noen av scopene man trenger, som f.eks. `altinn:authentication/systemregister.write`, er ikke allment tilgjengelige.
> For å få tilgang til disse for sin LPS-leverandørorganisasjon, må man ta kontakt med Altinn/Digdir - f.eks. via
> [servicedesk@altinn.no](mailto:servicedesk@altinn.no).

> [!TIP]
> Huk av "Tilgjengelig for alle" for å finne scopet `nav:utbetaling/oppgjorsrapporter` i selvbetjeningsportalen til
> Altinn.

> [!TIP]
> Vi anbefaler å legge til alle de scopene man vet at man kommer til å trenge når man først oppretter en
> Maskinporten-klient - både generiske altinn/digdir-scopes som
> 
> * `altinn:authentication/systemregister.write` - registrere system, se punkt 2
> * `altinn:authentication/systemuser.request.write` - lage systembruker-forespørsel, se punkt 3
> * `altinn:authentication/systemuser.request.read` - sjekke status på systembruker-forespørselene man har laget
> * `altinn:events.subscribe` - abonnere på [hendelser i Altinn](https://docs.altinn.studio/nb/events/subscribe-to-events/developer-guides/setup-subscription/), f.eks. "ny melding i dialogporten"
> * `digdir:dialogporten` - bruke [Dialogportens APIer](https://docs.altinn.studio/nb/dialogporten/)
>
> samt scopes for andre APIer man ønsker å kunne bruke systembruker mot, som
>
> * `nav:utbetaling/oppgjorsrapporter` - bruke Navs oppgjørsrapporter-API
> * `nav:helseytelser/sykepenger` - bruke Navs sykepenger-API

### 2. Registrer LPSet i Altinns systemregister

Det kan lages mange LPS-kunde-spesifikke systembrukere (se
[punkt 3](#3-lag-systembruker-forespørsel-for-kunde-virksomhet)) for en og samme maskinporten-klient + system.  Dette
punktet gjøres derfor typisk én gang per nye LPS, og kan derfor være enklest å gjøre fra Postman, CURL eller liknende.

> [!TIP]
> Etter at man har hentet Maskinporten-token med Maskinporten-klienten, anbefaler vi å veksle dette inn til et
> Altinn-token med GET til `https://platform.tt02.altinn.no/authentication/api/v1/exchange/maskinporten`.
> Vår erfaring er at denne vekslingen er nødvendig for å utføre deler av operasjonene mot Altinn beskrevet i denne
> guiden, > mens andre deler klarer seg med Maskinporten-tokenet.  Kall mot Nav sitt API for oppgjørsrapporter krever et
> Maskinporten-token, som _ikke_ er vekslet til et Altinn-token.

Selve registreringen av systemet gjøres med en POST til
`https://platform.tt02.altinn.no/authentication/api/v1/systemregister/vendor` hvor man bruker Altinn-tokenet for å
autentisere seg.  Se API-dokumentasjonen til Altinn
[her](https://docs.altinn.studio/nb/api/authentication/spec/#/SystemRegister/post_systemregister_vendor).

I POST-requesten spesifiserer man hvilke rettigheter det skal være mulig å gi til systembrukere knyttet til systemet.
For Nav sitt oppgjørsrapporter-API så spesifiserer man fortrinnsvis tilgang vha `"accessPackages"` for rapporttyper
som er knyttet til en eller flere tilgangspakker:
* [`lonn-personopplysninger-saerlig-kategori`](https://tjenesteoversikten.no/package/7c6d02b0-e0e9-45d6-b357-f2e929995475)
  for tilgang til bl.a. følgende ressurser
  * [`nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver)
    ("Oppgjørsrapport arbeidsgiver - refusjoner fra Nav", tidligere kjent som "K27")
* [`regnskapsforer-uten-signeringsrettighet`](https://tjenesteoversikten.no/package/a5f7f72a-9b89-445d-85bb-06f678a3d4d1),
  [`regnskapsforer-med-signeringsrettighet`](https://tjenesteoversikten.no/package/955d5779-3e2b-4098-b11d-0431dc41ddbe),
  eller [`regnskapsforer-lonn`](https://tjenesteoversikten.no/package/43becc6a-8c6c-4e9e-bb2f-08fe588ada21) for
  tilgang til bl.a. følgende ressurser:
  * [`nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver)
    ("Oppgjørsrapport arbeidsgiver - refusjoner fra Nav", tidligere kjent som "K27")
  * [`nav_utbetaling_oppgjorsrapport-trekkoppgjor`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-trekkoppgjor)
    ("Trekkoppgjør fra Nav", tidligere kjent som "T14")

For evt. rapporttyper man ikke finner noen passende tilgangspakke å gi rettigheter via, kan man spesifisere tilgang
direkte til ressurser vha `"rights"`: 
* [`nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-refusjon-arbeidsgiver)
  ("Oppgjørsrapport arbeidsgiver - refusjoner fra Nav", tidligere kjent som "K27")
* [`nav_utbetaling_oppgjorsrapport-trekkoppgjor`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-trekkoppgjor)
  ("Trekkoppgjør fra Nav", tidligere kjent som "T14")
* [`nav_utbetaling_oppgjorsrapport-trekkhendelser`](https://tjenesteoversikten.no/resource/nav_utbetaling_oppgjorsrapport-trekkhendelser)
  ("Trekkhendelser - tilbakemelding fra Nav", tidligere kjent som "T12")

> [!NOTE]
> Digdir skal pr. 7/12 2025
> ([kilde](https://offentlig-paas-no.slack.com/archives/C068V9FJQTD/p1765100712502559?thread_ts=1764934045.226669&cid=C068V9FJQTD))
> ha fått støtte for arv av tilgangspakke-tilganger fra hovedenhet til underenheter.
> 
> Dette betyr at dersom systembrukeren du lager kun skal brukes med rapporttyper som har en passende tilgangspakke,
> skal det ikke lenger være nødvendig å spesifisere tilganger til enkelt-ressurser i `"rights"`-delen av
> requesten (såfremt man lager systembrukeren på hovedenhet, slik vi anbefaler).
> 
> Vi anbefaler derfra nå at man fortrinnsvis bruker `"accessPackages"` for å spesifisere tilganger.

Se [her](https://github.com/navikt/sokos-oppgjorsrapporter/blob/main/kataloger/liksom-lps/altinn/systemregister/registrer%20nytt%20system.bru)
for eksempel på hvordan en "registrer nytt system"-request (for "LiksomSys", Navs test-LPS) kan se ut.

### 3. Lag systembruker-forespørsel for kunde-virksomhet

Dette vil måtte gjøres for hver nye sluttbruker (kunde) i LPSet, og er derfor mest hensiktsmessig å implementere støtte
for i programvarekoden til LPSet.

For å få lov til å opprette en systembrukerforespørsel på vegne av sluttbrukeren må man autentisere seg med et
Maskinporten-token for scopet `altinn:authentication/systemuser.request.write`; se
[punkt 1](#1-opprett-maskinporten-klient-for-lpset).

Systembrukerforespørselen opprettes med en POST til
`https://platform.tt02.altinn.no/authentication/api/v1/systemuser/request/vendor/`.
Autentisering foregår likt som i [punkt 2](#2-registrer-lpset-i-altinns-systemregister), men denne gangen med
`altinn:authentication/systemuser.request.write`-scopet. Se API-dokumentasjonen til Altinn
[her](https://docs.altinn.studio/nb/api/authentication/spec/#/RequestSystemUser/post_systemuser_request_vendor).

Ressurser og tilgangspakker spesifiseres på samme måte som i [punkt 2](#2-registrer-lpset-i-altinns-systemregister).

Se [her](https://github.com/navikt/sokos-oppgjorsrapporter/blob/main/kataloger/liksom-lps/altinn/systembruker-foresp%C3%B8rsel/opprett%20systembruker-foresp%C3%B8rsel.bru)
for eksempel på hvordan en "opprett systembruker-forespørsel"-request (for "LiksomSys", Navs test-LPS) kan se ut.

I requesten kan man også sette en `"redirectUrl"` som sluttbrukeren blir sendt tilbake til etter at hen har godkjent
forespørselen om systemtilgang i Altinn.
I responsen får man en `"confirmUrl`" som man skal sende sluttbrukeren videre til.

### 4. Få kunden til å godkjenne systembruker-forespørselen

Det er først når sluttbruker godkjenner systembruker-forespørselen at det blir laget systembruker.
Dette må gjøres ved at en person med tilstrekkelig mye Altinn-rettigheter for sluttbruker-organisasjonen går til
`"confirmUrl"` fra responsen i forrige steg, og godkjenner opprettelsen.

LPSet kan nå agere på vegne av sluttbrukeren via systembrukeren (med de rettighetene systembrukeren har).

### 5. Autentiser mot oppgjørsrapporter-APIet med systembruker

> [!NOTE]
> Se også [Altinns dokumentasjon](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/usetoken/)
> for info om "hvordan systembruker brukes etter at den er opprettet".

Dette gjøres hver gang man vil gjøre kall mot Navs oppgjørsrapporter-API.  Hvis man allerede har et gyldig
systembrukertoken for sluttbrukeren man handler på vegne av, kan man bruke dette helt til det utløper.

For å hente et Maskinporten-token for systembrukeren, må man legge til et ekstra systembruker-claim når man henter
tokenet med Maskinporten-klienten.
Les mer om Maskinporten-token for systembruker i Digdir sin dokumentasjon [her](https://docs.digdir.no/docs/Maskinporten/maskinporten_func_systembruker).
For å kunne kalle oppgjørsrapporter-APIet må man hente ut token for scopet `nav:utbetaling/oppgjorsrapporter`.

> [!IMPORTANT]
> Oppgjørsrapporter-APIet godtar **kun** tokens med nøyaktig scope `nav:utbetaling/oppgjorsrapporter`.
> Tokens med andre eller flere scopes avvises.

Eksempel på hvordan JSON Web Token-claimene kan se ut når man henter systembruker-token for en sluttbruker i Nav sitt
test-LPS, LiksomSys:
```
{
  "aud" : "https://test.maskinporten.no/",
  "scope" : "nav:utbetaling/oppgjorsrapporter",
  "iss" : "93d3f08d-c424-4e22-b874-aaa73c783df9",
  "authorization_details" : [ {
    "type" : "urn:altinn:systemuser"
    "systemuser_org" : {
      "authority" : "iso6523-actorid-upis",
      "ID" : "0192:313552381"
    },
  } ],
  "exp" : 1718124835,
  "iat" : 1718124715,
  "jti" : "89365ecd-772b-4462-a4de-ac36af8ef3e2"
}
```
