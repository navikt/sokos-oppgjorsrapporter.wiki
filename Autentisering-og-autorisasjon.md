## Systembruker

Lønns- og personalsystemer (eller "LPS") må bruke Altinn systembruker(e) for å aksessere Oppgjørsrapport-APIet.  Her følger en tilpasset versjon av [Altinns guide](https://docs.altinn.studio/nb/authorization/guides/system-vendor/system-user/) for å opprette en systembruker.

Mye av strukturen her er lånt fra [tilsvarende guide](https://github.com/navikt/sykepenger-im-lps-api/wiki/5.-Autentisering-og-autorisasjon) for Navs Sykepenge-API.

### Opprett Maskinporten-klient for LPSet

For å kunne registrere et "system" for LPSet i Altinns systemregister (neste punkt), må man først ha en Maskinporten-klient med nødvendige scopes.

> [!TIP]
> Vi anbefaler å legge til alle de scopene man vil trenge når man først oppretter en Maskinporten-klient - både generiske altinn/digdir-scopes som
> * `altinn:authentication/systemregister.write`
> * `altinn:authentication/systemuser.request.write`
> * `altinn:authentication/systemuser.request.read`
> * `altinn:events.subscribe`
> * `digdir:dialogporten`
>
> samt scopes for andre APIer man ønsker å kunne bruke systembruker mot, som
>
> * `nav:utbetaling/oppgjorsrapporter`
> * `nav:helseytelser/sykepenger`

### Registrer LPSet i Altinns systemregister

### Lag systembruker-forespørsel for kunde-virksomhet

### Få kunden til å godkjenne systembruker-forespørselen

### Autentiser mot Oppgjørsrapport-APIet med systembruker
