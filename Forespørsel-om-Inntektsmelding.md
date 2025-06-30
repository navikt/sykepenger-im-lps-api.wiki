Når en sykmeldt arbeidstaker søker om sykepenger fra Nav (og arbeidsgiverperioden er ferdig), vil Nav be arbeidsgiver om Inntektsmelding. 
I APIet kalles dette en Forespørsel. 
Hver forespørsel har en unik identifikator kalt NavReferanseId. Denne id skal benyttes ved innsending av inntektsmeldingen. Det er ikke mulig å sende inntektsmelding via APIet uten å ha først mottatt en forespørsel. 
I noen spesialtilfeller vil Nav aldri sende forespørsel (eksempelvis kort fravær der arbeidsgiver likevel ikke skal betale arbeidsgiverperioden). I disse tilfellene må arbeidsgiver sende inntektsmelding manuelt, via web-skjema / selvbetjeningsløsning på nav.no. 

En forespørsel har tre mulige tilstander (Status): AKTIV, BESVART og FORKASTET.

**AKTIV** - Forespørselen er ikke besvart, Nav venter på inntektsmelding. 
Arbeidsgiver kan sende inntektsmelding som refererer til denne forespørselen. 

**BESVART** - Forespørselen endrer status fra AKTIV til BESVART når Nav har mottatt en gyldig Inntektsmelding for denne forespørselen. "Gyldig inntektsmelding" betyr at Nav verifiserer korrekt syntaks (skjer umiddelbart ved mottak) og forretningslogikk (gjøres asynkront i backend). Forespørselen endres til BESVART samtidig som Nav gir tilhørende Inntektsmelding statusen GODKJENT. 
Arbeidsgiver har mulighet til å korrigere en innsending ved å sende inn en endring som refererer til den besvarte forespørselen. Merk at en forespørsel med status BESVART, aldri kan endre status. Innsender må selv verifisere at den korrigerende inntektsmeldingen får status GODKJENT. 
En forespørsel kan altså besvares flere ganger, det vil alltid være den siste (nyeste) inntektsmelding som benyttes i saksbehandlingen hos Nav. 

**FORKASTET** - Forespørselen er trukket tilbake. Dette kan skje hvis en søknad trekkes tilbake eller erstattes av en ny søknad. Eller hvis Nav får nye opplysninger i sykepengesaken, dette kan for eksempel være et sykefravær hos en annen arbeidsgiver, som dikterer et nytt skjæringspunkt.
Kun forespørsler med status AKTIV, kan bli FORKASTET. 
En FORKASTET forespørsel kan ikke lenger besvares (sende inn inntektsmelding). 
Når en forespørsel blir FORKASTET, vil som oftest arbeidsgiver samtidig motta en ny AKTIV forespørsel som skal besvares. Unntaket er når en søknad kanselleres eller endres av den sykmeldte, slik at det ikke lengre blir noen sykepengesak / behov for inntektsmelding.