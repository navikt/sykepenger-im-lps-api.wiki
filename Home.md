# Kom i gang

Her finner du informasjon om Nav sitt API for Inntektsmelding - Sykepenger og teknisk informasjon om hvordan Lønns- og Personalsystemer (**LPS**), også kalt SluttbrukerSystem (**SBS**) kan koble seg til dette APIet. 

# Kort om tjenesten

Arbeidsgiver skal sende inn inntektsmelding for arbeidstakere som søker om ytelsen sykepenger. 

Etter endt arbeidsgiverperiode (**AGP**), sender den sykmeldte søknad om sykepenger til Nav. 
Nav oppretter så en **Forespørsel** om **Inntektsmelding** som sendes til den sykmeldtes arbeidsgiver. 

Arbeidsgiver besvarer forespørselen ved å sende inn en Inntektsmelding til Nav. Typisk inneholder denne opplysninger fra Arbeidsgiver om Arbeidsgiverperiode, Inntekt og evt. Refusjon.

Dette APIet gir LPS mulighet til å hente forespørsler og innsendte inntektsmeldinger på vegne av sine kunder (Arbeidsgivere).
LPS må være registrert som en Systemleverandør i Altinn.
Arbeidsgiveren må gi LPS samtykke til å opprette en **Systembruker** 



For mer utfyllende informasjon om sykepenger og inntektsmelding, se [https://www.nav.no/arbeidsgiver/sykepenger](https://www.nav.no/arbeidsgiver/sykepenger) og [https://www.nav.no/arbeidsgiver/inntektsmelding](https://www.nav.no/arbeidsgiver/inntektsmelding)


# Arbeidsforhold

Alle arbeidsforhold det skal sendes inntektsmelding for, må være rapportert i a-ordningen.

Inntektsmeldingen sendes med org.nr for underenhet som avsender.
Som hovedregel skal arbeidsgiver sende én inntektsmelding for underenheten. Er det flere arbeidsforhold i samme underenhet skal inntekter og gradering av fravær slås sammen og leveres i samme melding.


# Endringer/nye opplysninger
Hvis arbeidsgiver ønsker å sende inn en melding for å endre tidligere innsendte opplysninger eller gi flere opplysninger enn i tidligere inntektsmelding, så skal det sendes inn en korrigert inntektsmelding. Meldingen skal være komplett og inneholde både opplysningene som er og ikke er endret.


# Tilganger

For å få tilgang til å bruke API for inntektsmeldingen, må systemet ta i bruk konseptet systembruker. 
Se [2. Autentisering og autorisasjon](https://github.com/navikt/sykepenger-im-lps-api/wiki/2.-Autentisering-og-autorisasjon)

# Informasjonselementene i inntektsmeldingen

## Referanser

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
| navReferanseId|Nav referanseID|


## Arbeidsgiverperioden

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|agp|Arbeidsgiverperioden|
| perioder |liste av perioder i agp|
|egenmeldinger|egenmeldingsdager|
|redusertLoennIAgp|Redusert eller ikke utbetalt lønn i arbeidsgiverperioden|
|beloep|Beløp utbetalt i arbeidsgiverperioden|
|begrunnelse|Begrunnelse for redusert eller ikke utbetalt lønn i arbeidsgiverperioden|

### Egenmeldinger
| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|fom|dato fra og med|
|tom|dato til og med|


## Redusert lønn i arbeidsgiverperioden

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
| redusertLoennIAgp|Redusert lønn i arbeidsgiverperioden|
|beloep|Det samlede bruttobeløpet arbeidsgiver har utbetalt i arbeidsgiverperioden. Dersom det ikke er utbetalt noe beløp, skal beløpet settes til 0.|
|begrunnelse|Begrunnelse for redusert eller ikke utbetalt lønn i arbeidsgiverperioden|



### Begrunnelser for redusert eller ikke utbetalt lønn i arbeidsgiverperioden

| Begrunnelser  | Beskrivelse|
| :-------------| :----------- |
| ArbeidOpphoert|Beløpet er redusert fordi arbeidsforholdet opphørte i arbeidsgiverperioden|
| BeskjedGittForSent|Beløpet er redusert eller satt til 0,- fordi melding om fraværet kom for sent, eller fordi sykmelding ikke ble sendt i tide|
| BetvilerArbeidsufoerhet|Arbeidsgiveren bestrider at arbeidstakeren er arbeidsufør|
| FerieEllerAvspasering|Som følge av lovbestemt ferie eller avspasering har det gått under 16 dager siden arbeidet ble gjenopptatt|
| FiskerMedHyre|Beløpet er ikke utbetalt ettersom arbeidstakeren er fisker med hyre|
| FravaerUtenGyldigGrunn|Beløpet er redusert som følge av fravær uten gyldig fraværsgrunn|
| IkkeFullStillingsandel|Arbeidstakeren har ikke gjenopptatt sin stillingsandel i sin helhet etter forrige sykefravær|
| IkkeLoenn|Beløp er ikke utbetalt ettersom det ikke foreligger avtale om videre arbeid i arbeidsgiverperioden|
| LovligFravaer|Beløpet er redusert som følge av lovlig fravær uten rett til lønn|
| ManglerOpptjening|Beløp er ikke utbetalt fordi kravet om fire ukers opptjeningstid i virksomheten ikke er oppfylt|
| Permittering|Beløpet er redusert eller ikke utbetalt som følge av permittering|
| Saerregler|Beløpet er redusert eller ikke utbetalt som følge av særskilte unntaksbestemmelser i regelverket|
| StreikEllerLockout|Beløpet er redusert eller ikke utbetalt som følge av streik eller lockout|
| TidligereVirksomhet|Beløpet er redusert eller ikke utbetalt fordi arbeidsgiverperioden helt eller delvis ble gjennomført hos tidligere arbeidsgiver|

## Beregnet inntekt
| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|inntekt|Oppgi inntekt i samsvar med folketrygdloven § 8-28. Beløpet skal angis som et månedsbeløp|
|beloep||
|endringAarsak|Liste over endringsårsaker|
|endringsAarsaker|Dersom inntekten ikke skal beregnes etter [hovedregelen](https://www.nav.no/arbeidsgiver/inntektsmelding#beregningsregler-for-sykepenger) for beregning av sykepenger, skal årsaken til dette fylles ut i dette feltet|

### Årsak til at inntekten ikke skal beregnes etter hovedregelen i folketrygdloven § 8-28

Månedsinntekten fastsettes som hovedregel på grunnlag av et gjennomsnitt av inntektene som er rapportert til a-ordningen i de tre siste kalendermånedene før sykefraværet startet. Denne perioden omtales som beregningsperioden.
Dersom den ansatte i løpet av beregningsperioden har hatt varig lønnsendring, endring i arbeidstid, ubetalt permisjon, ferie, sykefravær eller permittering, skal vårt forslag til månedsinntekt justeres.

| Årsaker  | Beskrivelse|
| :-------------| :----------- |
|Bonus|Bonusinntektene som er utbetalt i beregningsperioden er et resultat av arbeidstakerens egen arbeidsinnsats, og ville bortfalt ved et sykefravær|
|Ferie|Arbeidstaker har hatt ferie, som regnes som lovlig fravær, i beregningsperioden|
|Ferietrekk|Det er gjort trekk i lønn som følge av ferie i én eller flere av månedene i beregningsperioden|
|Nyansatt|Arbeidsforholdet har hatt så kort varighet at inntekt ikke er rapportert inntekt til a-ordningen for tre fullstendige kalendermåneder|
|NyStilling|Arbeidstakeren har startet i en ny stilling i virksomheten|
| NyStillingsprosent|Arbeidstakeren har fått endret stillingsprosent i arbeidsforholdet|
|Permisjon|Arbeidstaker har hatt permisjon, som regnes som lovlig fravær, i beregningsperioden|
|Permittering|Arbeidstaker har vært permitert, som regnes som lovlig fravær, i beregningsperioden|
|Sykefravaer|Arbeidstakeren har hatt lovlig sykefravær i beregningsperioden|
|Tariffendring|Inntektsendring som følge av tariffendringer. Skal kun oppgis i forbindelse med korrigert inntektsmelding|
| VarigLoennsendring|Arbeidstakeren har fått varig lønnsendring i løpet av eller etter beregningsperioden, men før tidspunktet for arbeidsuførhet|

## Refusjon

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|beloepPerMaaned|Dersom arbeidsgiver krever refusjon, skal refusjonsbeløpet oppgis. Beløpet angis som månedsbeløp|
|endringer|Endringer i refusjon i sykefraværsperioden|

### Endring i refusjon
| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|beloep|Endret refusjonsbeløp (beloep = 0 ved stopp av refusjon)|
|startdato|Startdato for refusjonsendring|

## Arbeidsgiver og arbeidstaker

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|sykmeldtFnr|fødselsnummer for sykmeldt|
|arbeidsgiverTlf|Telefonnummer arbeidsgiver|
|aarsakInnsending|Årsak til innsending (Ny/Endring). Ny inntektsmelding eller korrigering av allerede innsendt inntektsmelding|

## Avsendersystem

| Feltnavn      | Beskrivelse|
| :-------------| :----------- |
|systemNavn|Navn på LPS-system|
| systemVersjon|Versjon av LPS-system|


