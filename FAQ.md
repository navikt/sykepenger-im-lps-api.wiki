## Forespørsel 

**Når sendes det ut en forespørsel om inntektsmelding?** 
> Normaltilfellet for å sende ut forespørsel er at den sykmeldte har søkt om sykepenger, perioden for sykefraværet går utover arbeidsgiverperioden (16 dager). Dette inkluderer innmeldte egenmeldingsdager.
> Den sykmeldte får mulighet til å søke når perioden for sykmeldingen er ferdig, eller hvis sykefraværet går utover 31 dager (vi deler opp lange sykmeldinger i flere søknader).

<br>

<br>

## Inntektsmelding 

**Vil det være mulig å matche en innsending av inntektsmelding mot én kvittering?**
> Ja, man vil få en inntektsmeldingID ved innsending som kan brukes for å matche med kvittering. 

<br>

**Har det noe å si at for eksempel agp er i inntektsmeldingen som sendes inn selv om det ikke er forespurt eksplisitt i forespørselen?**
> Ja, vi aksepterer agp i inntektsmeldingen selv om den ikke er forespurt. Det skal brukes for å håndtere at arbeidsgiver vet at det er ny arbeidsgiverperiode, selv om Nav i utgangspunktet ikke tror at det skal være ny arbeidsgiverperiode. 

<br>

**Det står det at man skal sende en korrigerende inntektsmelding for å endre tidligere opplysninger i en inntektsmelding. Vil det si at man besvarer samme forespørsel på nytt (med samme navReferanseId)?**
> Ja, det stemmer. Man svarer da på samme forespørsel på nytt med samme navReferanseId. Viktig å presisere at alt må sendes på nytt, ikke bare feltet man ønsker å endre.

<br>

**Gitt at vi får flere inntektsmeldinger for samme navReferanseId - hvordan vet vi hvilken av inntektsmeldingene som er den siste, gjeldende?**
> I utgangspunktet er det den siste innsendte (`innsendtTid`) med status GODKJENT som gjelder, i betydningen godkjent av Nav. Dersom det finnes en nyere innsendt med status MOTTATT, vil denne enten kunne bli GODKJENT (og overta plassen som den gjeldende godkjente innsendingen), eller FEILET (ignoreres av saksbehandler / prosess i Nav)

<br>

**Hvordan håndteres inntektsmelding for flere arbeidsforhold i samme underenhet?**
> Når det gjelder dette spørsmålet er ikke alle avklaringer helt på plass internt i Nav. Det vi har landet på når det kommer til APIet slik det er nå er at vi ikke tar med oss arbeidsforholdsID for innsending av inntektsmelding. Man må da sende inntektsmelding på arbeidsgiversiden på nav.no. Løsning for hvordan dette skal gjøres der er ikke klart pr. nå, men det skal da være mulig å fordele inntekter mellom flere arbeidsforhold i samme underenhet, gitt at det også er forskjellig gradering på sykefraværet.

<br>

**Hvorfor støtter ikke APIet mulighet for å sende inn inntektsmeldinger uten forespørsel (Egeninitiert inntektsmelding)?**
> Grunnen til at vi ikke støtter dette i APIet er for å begrense mengden av innsendte inntektsmeldinger som Nav ikke trenger. Dette er et stort problem i dagens API. Vi får inn veldig mange inntektsmeldinger vi ikke behandler. Skal man sende inn en inntektsmelding som det ikke har kommet forespørsel på så må man gå til arbeidsgiversiden på [nav.no](http://nav.no/) og sende inn derfra. 

<br>

**I hvilke tilfeller vil man ikke få en forespørsel selv om det skal sendes inn inntektsmelding (må behandles manuelt)?**
> Tilfeller vi vet om, hvor vi i dag ikke sender ut forespørsler er:

> * Arbeidstaker har ikke meldt inn egenmeldingsdager til Nav. Nav vet derfor ikke at sykefraværet går utover arbeidsgiverperioden.
> * Arbeidsgiver skal ikke betale hele eller deler av arbeidsgiverperioden, og sykefraværet er under 16 dager.
> * Saker hvor det ikke foreligger elektronisk søknad (ofte søknader basert på utenlandske sykmeldinger der den sykmeldte ikke har digital tilgang)
> * Arbeidstaker har sykmelding for enkeltstående behandlingsdager

<br>

**Vil inntektsmelding for behandlingsdager støttes i APIet?**
> Nei, dette vil være en av unntakene der man må sende inntektsmelding manuelt på arbeidgiversiden på [nav.no](http://nav.no/)

<br>

<br>

## Kvittering på inntektsmelding 

**Kan en kvittering endre seg etter at vi har mottatt den? Hvis ja, gjelder dette alle felter? Vil vi i så fall hente en ny kvittering med samme navReferanseId, men en ny inntektsmeldingsId?**
> Kvitteringer endrer seg ikke, med unntak av feltene status og statusmelding.
> Initielt ved innsending er status MOTTATT. Etter validering av forretningsregler, vil status oppdateres til endelig tilstand GODKJENT eller FEILET. Man kan hente kvitteringer med både navReferanseId og inntektsmeldingId.
> Kvittering med navReferanseId = alle innsendte. InntektsmeldingId → en innsending.

<br>

**Kan kvitteringen for en innsendt inntektsmelding inneholde mer informasjon enn det vi sendte inn? For eksempel, kan den vise en arbeidsgiverperiode som vi ikke oppga, eller en annen periode enn den vi sendte?**
> I utgangspunktet er det det samme som ligger i kvittering som dere har sendt inn, men det er er par ekstra felter: 
Status, ID, InnsendtTid, APIversjon, Type, orgnr. fra token.  Dette kan det komme endringer på, men det er slik det ser ut pr. nå. 

<br>

<br>

## Overgang fra gammelt API (Altinn 2) til nytt API

**Kan vi forvente en glidende overgang mellom gammel og ny flyt, eller vil det gamle "skrus av" når det nye settes i gang?**
> Det er mulig med flytende overgang, men inntektsmeldinger dere sender inn via gammelt api (Altinn 2), vil ikke kunne hentes / vises i nytt API. Forespørsler kan potensielt endre status til besvart på bakgrunn av innsendt inntektsmelding via det gamle APIet, men dette er ikke garantert. Ettersom disse innsendingene ikke har noen referanse til forespørsel / referanseId og ikke nødvendigvis havner i samme verdikjede internt i Nav.

<br>

<br>

## Andre ytelser som krever inntektsmelding

**Vil det komme API for innsending av inntektsmelding for de andre ytelsene som krever inntektsmelding?**
> Nei, pr nå så er det kun sykepenger som har besluttet å ha API for innsending av inntektsmelding. 

<br>

**Er det tenkt på noen som helst maskinell mulighet for LPS å få tak i kvittering for innsendt inntektsmelding for de andre ytelsene?**
> Løsning for dette diskuteres og det vil komme mer informasjon når de som er ansvarlig for de andre ytelsene har kommet lengre. 

## Andre spørsmål

**Blir det fortsatt slik i Altinn3 at det vil kunne bli flere søknader per sykmelding dersom sykmeldingen er lang?**
> Ja, ingen endringer her.

<br>

**I den gamle Altinn 2 løsningen fantes det en begrensing i antall elementer APIet kunne gi i respons. Om man nådde denne begrensingen fikk man i responsen en header som heter X-Warning-limit-reached. Vil det eksistere lignende begrensinger i det nye APIet og hvordan blir det indikert isåfall?**

> Ja, vi kommer til å innføre en begrensing, og tenker at en slik header er fornuftig å sette da ja. Vår initielle tanke var å begrense max antall til 1000 entiteter per kall. (Åpne for innspill på dette! Feks om antall er for lite/for stort) 



