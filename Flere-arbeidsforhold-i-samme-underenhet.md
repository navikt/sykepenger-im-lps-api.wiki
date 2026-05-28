
Nav legger til grunn følgende prinsipper for håndtering av tilfeller der en arbeidstaker har flere arbeidsforhold i samme underenhet:

1. Sykmelding skal håndteres på underenhetsnivå, også når arbeidstakeren har flere arbeidsforhold i samme underenhet. Altså
én sykmelding per underenhet.
1. Arbeidsgiver skal være primærkilde til supplerende informasjon i de få sakene der flere arbeidsforhold i samme underenhet faktisk påvirker beregningsgrunnlaget for sykepenger. 

<br>

### Hovedregel
I tilfeller der arbeidstaker har flere arbeidsforhold i samme underenhet, skal inntektsmeldingen som hovedregel bygge på samlet informasjon for underenheten.

Med hovedregel menes tilfeller der flere arbeidsforhold ikke påvirker beregningsgrunnlaget. Dette gjelder blant annet når:

* arbeidstaker er 100 % sykmeldt fra alle arbeidsforhold, eller
* arbeidstaker er gradert sykmeldt og fraværende fra alle arbeidsforhold, eller
* arbeidstaker har tilnærmet likt lønnsnivå i alle arbeidsforhold 

I disse tilfellene kan arbeidsgiver rapportere ett samlet beregningsgrunnlag i én inntektsmelding. Dette støttes fullt ut i
den ordinære flyten for forespørsel og innsending av inntektsmelding via API-et for innsending av inntektsmelding fra lønns-
og personalsystemer.

<br>

### Unntaksregel (Under arbeid) 
I tilfellene der hovedregelen ikke gjelder, vil Nav etablere en egen løsning på nav.no der arbeidsgiver kan gi supplerende opplysninger om hvordan flere arbeidsforhold påvirker beregningsgrunnlaget. Dette er nødvendig for å sikre korrekt fastsetting av sykepenger i disse sakene. Det gjelder i tilfeller der alle kriteriene under er oppfylt:

* arbeidstakeren er gradert sykmeldt, og
* arbeidstakeren er fraværende kun i deler av arbeidsforholdene, og 
* det er forskjeller i lønnsnivå for de forskjellige arbeidsforholdene. 


Arbeidsgiver må sende inntektsmelding for slike tilfeller på nav.no, og de kan ikke håndteres via API-et for innsending av inntektsmelding fra lønns- og personalsystemer. 

<br>

### Fremgangsmåte: 
1. Logg inn på: https://arbeidsgiver.nav.no/min-side-arbeidsgiver/ 
2. Finn forespørsel om inntektsmelding for gjeldende sykepengesak. 
  * a. Som hovedregel så finner man denne i saksoversikten.
  * b. Gjelder dette en sak hvor det ikke er forespurt inntektsmelding må man opprette en manuell inntektsmelding og velge "annen årsak" og deretter velge gjeldende søknadsperiode det er søkt sykepenger for. 
3. Fyll ut skjema:
  * a. Når man åpner skjema for å sende inntektsmelding for en person som har registrert flere arbeidsforhold i samme underenhet (Aa-registeret) så vil skjema se ut som en vanlig inntektsmelding, men i tillegg ha en egen seksjon _Månedslønn - Flere arbeidsforhold_. 
  * b. Bekrefte at personen ikke har lik eller tilnærmet lik lønn i arbeidsforholdene, og ikke er sykmeldt fra alle arbeidsforhold. 
  * c. For hvert arbeidsforhold, oppgi spesifisert månedslønn, faktisk stillingsprosent (i beregningsperioden) og hvorvidt sykmeldingen gjelder dette arbeidsforholdet. (Den totale inntekten for arbeidsforholdene må stemme overens med den totale inntekten for underenheten rapportert i a-ordningen for beregningsperioden.) 
