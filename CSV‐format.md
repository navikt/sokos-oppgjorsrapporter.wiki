# CSV-format

CSV-filen tilsvarer det som tidligere ble levert i henholdsvis K27-, T14- og T12-filene,
og har samme feltstruktur som disse. Feltseparator er semikolon (`;`), og tegnsettet er
**ISO-8859-1**. Eventuelle tegn som ikke lar seg representere i **ISO-8859-1** vil bli til `?`.

---

## ref-arbg (tidligere kjent som K27) – Oppgjørsrapport arbeidsgiver - refusjoner fra Nav

Én rad per transaksjonslinje. Feltene er i fast rekkefølge:

| # | Felt | Format |
|---|------|--------|
| 1 | Nav-enhetsnummer | 4 siffer |
| 2 | Organisasjonsnummer (hovedenhet) | 9 siffer |
| 3 | Bedriftsnummer (underenhet) | 9 siffer |
| 4 | Ytelseskode | 1 alfanumerisk tegn | For detaljert info se [her](https://www.nav.no/arbeidsgiver/oppgjorsrapport#oppgjorsrapport-feriepenger) 
| 5 | Fødselsnummer | 11 siffer |
| 6 | Fra-dato for ytelsen | ÅÅÅÅMMDD (eller `00000000` hvis ikke satt) |
| 7 | Bankkonto utbetalt til | 11 tegn |
| 8 | Navn på person | Maks 25 tegn | Navn på person, padding med mellomrom til høyre hvis kortere. Semikolon erstattes med mellomrom
| 9 | Til-dato for ytelsen | ÅÅÅÅMMDD (eller `00000000` hvis ikke satt) |
| 10 | Beløp | 11 tegn | Beløp i ører (10 siffer + fortegn). Kreditbeløp (negative) får '-' på slutten, debetbeløp får ' '
| 11 | Reservert felt | `0000000000 ` | hardkodet (10 nuller + mellomrom)
| 12 | Maks-dato | ÅÅÅÅMMDD (eller `00000000` hvis ikke satt) |

**Eksempel:**
```csv
0220;983887457;987654321;S;12345678901;20251001;12345678901;HANSEN KARI             ;20251031;0000025000 ;0000000000 ;00000000
0220;983887457;987654321;F;23456789012;20251101;12345678901;OLSEN OLE               ;20251130;0000015000-;0000000000 ;00000000
```

---

## trekk-kred (tidligere kjent som T14) – Trekkoppgjør fra Nav

Filen inneholder linjer av ulike typer, angitt av første kolonne:

| Type | Innhold |
|------|---------|
| `H` | **Hodelinje** (én per rapport): brevdato, mottakernavn, utbetalingsdato, orgnr, , kontonummer, tssid, fom dato for yttelsen, tom dato for yttelsen|
| `E` | **Trekklinje** (én per trekk): arkivreferansenummer, Nav-enhetsnummer, Nav-enhetsnavn, saksreferanse, arbeidsgivers organisasjonsnummer, fødselsnummer, navn, fom dato for trekk, tom dato for trekk, beløp, KID-status |
| `D` | **Delsum** per Nav-enhet |
| `A` | **Delsum** per arkivreferanse |
| `T` | **Totalsum** for kreditor |


**Eksempel:**
```csv
H;20260217;MOLDE KOMMUNE;20260217;921221967; ;42141415926;80000815306;20260201;20260228,
E;235753327;8020;;Molde barnevern;000000003;15267807496;Dolly DUCK MED VENNER;20260201;20260228;10000;KU,
E;235753327;8020;;Molde kommune;000000002;15267807496;DeDaDe DaDeDa;20260201;20260228;17500;KU,
D;27500,
E;235753327;4819;;Molde barnevern;000000001;15267807496;DONALD DUCK MED VENNER;20260201;20260228;15000;KU,
D;15000,
A;42500,
E;235750560;8020;NAV Økonomi Stønad;Barnevernstjenesten;895821802;19486545678;JJJJJCCCCCBBB AAAAAAAAAAA;20260201;20260228;-20000;KU,
E;235750560;8020;NAV Økonomi Stønad;Frivillig forvaltning, H. Berg;895821802;29667789766;BURGER MED POMMES FRITES;20260201;20260228;25000;KU,
D;5000,
E;235750560;4819;;Molde barnevern;000000004;15267807496;Mr DUCK;20260201;20260228;37500;KU,
D;37500,
A;42500,
T;85000,
```

---

## trekk-hend (tidligere kjent som T12) – Trekkhendelser - tilbakemelding fra Nav

Filen inneholder linjer av ulike typer, angitt av første kolonne:

| Type | Innhold |
|------|---------|
| `H` | **Hodelinje** (én per rapport): mottakertype (`kreditor`/`namsmann`), dato trekk fremkjørt, mottaker organisasjonsnummer, mottaker navn, adresselinje 1, adresselinje 2, adresselinje 3, postnr, poststed, land |
| `T` | **Transaksjonslinje** (én per hendelse): orgnr til motpart (namsmann eller kreditor), navn, Kreditors KID/referanse, debitors fødselsnummer, debitors navn, type hendelse |

**Eksempel: trekk-hend (kreditor)**
```csv
H;kreditor;21.04.2026;859503241;McDuck inkasso AS;Postboks 313;;;3158;ANDEBY;
T;087453421;NAMSFOGDEN I ANDEBY;0107036257420540624;18453866986;Donald Duck;Ingen ytelse;
T;141619942;NAMSFOGDEN I GÅSEBY;0103064541812328464;22468528375;Gulbrand Gråstein;Opphør ytelse;
```

**Eksempel: trekk-hend (namsmann)**
```csv
H;namsmann;21.04.2026;087453421;NAMSFOGDEN I ANDEBY;Postboks 313;;;3158;;
T;859503241;McDuck inkasso AS;0107036257420540624;18453866986;Donald Duck;Ingen ytelse;
T;134907843;RIKERUD COLLECTION AS;5900562964792591;24508924131;Guffen Gås;Ingen ytelse;
T;134907843;RIKERUD COLLECTION AS;01626785861606857982;28482019570;Petter Smart;Opphør ytelse;
```
