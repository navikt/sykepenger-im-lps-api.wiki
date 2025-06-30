## Forespørsel 

### Når sendes det ut en forespørsel om inntektsmelding? 
> Normaltilfellet for å sende ut forespørsel er at den sykmeldte har søkt om sykepenger, perioden for sykefraværet går utover arbeidsgiverperioden (16 dager). Dette inkluderer innmeldte egenmeldingsdager.
> Den sykmeldte får mulighet til å søke når perioden for sykmeldingen er ferdig, eller hvis sykefraværet går utover 31 dager (vi deler opp lange sykmeldinger i flere søknader).

<br>

<br>

## Inntektsmelding 

### Vil det være mulig å matche en innsending av inntektsmelding mot én kvittering? 
> Ja, man vil få en inntektsmeldingID ved innsending som kan brukes for å matche med kvittering. 

<br>

### Har det noe å si at for eksempel agp er i inntektsmeldingen som sendes inn selv om det ikke er forespurt eksplisitt i forespørselen?
> Ja, vi aksepterer agp i inntektsmeldingen selv om den ikke er forespurt. Det skal brukes for å håndtere at arbeidsgiver vet at det er ny arbeidsgiverperiode, selv om Nav i utgangspunktet ikke tror at det skal være ny arbeidsgiverperiode. 

<br>

### Det står det at man skal sende en korrigerende inntektsmelding for å endre tidligere opplysninger i en inntektsmelding. Vil det si at man besvarer samme forespørsel på nytt (med samme navReferanseId)?
Ja, det stemmer. Man svarer da på samme forespørsel på nytt med samme navReferanseId. Viktig å presisere at alt må sendes på nytt, ikke bare feltet man ønsker å endre.

<br>

### Gitt at vi får flere inntektsmeldinger for samme navReferanseId - hvordan vet vi hvilken av inntektsmeldingene som er den siste, gjeldende?
I utgangspunktet er det den siste innsendte (`innsendtTid`) med status GODKJENT som gjelder, i betydningen godkjent av Nav. Dersom det finnes en nyere innsendt med status MOTTATT, vil denne enten kunne bli GODKJENT (og overta plassen som den gjeldende godkjente innsendingen), eller FEILET (ignoreres av saksbehandler / prosess i Nav)

<br>

### Hvordan håndteres inntektsmelding for flere arbeidsforhold i samme underenhet? 
Når det gjelder dette spørsmålet er ikke alle avklaringer helt på plass internt i Nav. Det vi har landet på når det kommer til APIet slik det er nå er at vi ikke tar med oss arbeidsforholdsID for innsending av inntektsmelding. Man må da sende inntektsmelding på arbeidsgiversiden på nav.no. Løsning for hvordan dette skal gjøres der er ikke klart pr. nå, men det skal da være mulig å fordele inntekter mellom flere arbeidsforhold i samme underenhet, gitt at det også er forskjellig gradering på sykefraværet.

<br>

### Hvorfor støtter ikke APIet mulighet for å sende inn inntektsmeldinger uten forespørsel (Egeninitiert inntektsmelding)? 
Grunnen til at vi ikke støtter dette i APIet er for å begrense mengden av innsendte inntektsmeldinger som Nav ikke trenger. Dette er et stort problem i dagens API. Vi får inn veldig mange inntektsmeldinger vi ikke behandler. Skal man sende inn en inntektsmelding som det ikke har kommet forespørsel på så må man gå til arbeidsgiversiden på [nav.no](http://nav.no/) og sende inn derfra. 

<br>

### I hvilke tilfeller vil man ikke få en forespørsel selv om det skal sendes inn inntektsmelding (må behandles manuelt)? 
Tilfeller vi vet om, hvor vi i dag ikke sender ut forespørsler er:

* Arbeidstaker har ikke meldt inn egenmeldingsdager til Nav. Nav vet derfor ikke at sykefraværet går utover arbeidsgiverperioden.
* Arbeidsgiver skal ikke betale hele eller deler av arbeidsgiverperioden, og sykefraværet er under 16 dager.
* Saker hvor det ikke foreligger elektronisk søknad (ofte søknader basert på utenlandske sykmeldinger der den sykmeldte ikke har digital tilgang)
* Arbeidstaker har sykmelding for enkeltstående behandlingsdager

<br>

### Vil inntektsmelding for behandlingsdager støttes i APIet? 
Nei, dette vil være en av unntakene der man må sende inntektsmelding manuelt på arbeidgiversiden på [nav.no](http://nav.no/)
