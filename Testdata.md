## Bestille tilgang til Nav sin testdataapplikasjon Dolly

### Slik bestiller du tilgang til Dolly
1. Send organisasjonsnummeret til leverandøren av sluttbrukersystemet (hovedenhet) på e-post til: dolly@nav.no

Team Dolly legger organisasjonsnummeret inn i en tabell i Dolly som er koblet til Altinn.

2. Når du har fått bekreftelse på at organisasjonsnummeret er registrert, må den som er ansvarlig for Altinn (eller en delegert person) logge seg inn på Altinn og gi hver relevant ansatt eller konsulent tilgang til tjenesten Dolly.

(Altinn lar deg velge "Hvem vil du bruke Altinn på vegne av", og det er orgnummer som Dolly har gitt tilgang for som skal benyttes.)

Velg `Tilgangsstyring` og `Brukere`

Opprett bruker eller velg en eksisterende og i åpen personvisning velg `Enkelttjenester`
og `+ Gi fullmakt` , og søk etter tjeneste Dolly.

Når denne er funnet -> `+ Gi fullmakt` en gang til, og `Gi fullmakt` en gang til. Resultatet skal se slik ut:

<img width="987" height="209" alt="image (2)" src="https://github.com/user-attachments/assets/77b009c6-3c32-423e-a193-74a641d68a29" />

3. Logg inn i [Dolly](https://dolly.ekstern.dev.nav.no/login) (innlogging med BankID).

4. Ved første innlogging vil du bli bedt om å fylle inn noen opplysninger — dette gjøres kun én gang. Ved senere innlogginger slipper du dette steget.



## Opprette gruppe i Dolly

For å holde orden kan det være lurt å gruppere testpersonene du oppretter:



<img width="964" alt="Skjermbilde 2025-10-13 kl  07 32 56" src="https://github.com/user-attachments/assets/1aab5c7f-de57-4cc7-b5cd-2dcf365c08bb">

- Klikk «Ny gruppe», gi den et navn og beskriv formålet.
- Klikk «Opprett og gå til gruppe».




## Opprette testarbeidsgiver i altinn

Hvis dere ikke allerede har en arbeidsgiver å teste med i Altinn, kan dere hente en tilfeldig arbeidsgiver:

- Gå til [altinn tt02](https://info.tt02.altinn.no) og logg inn med «TestID på høyt nivå».


<img width="581" height="893" alt="Skjermbilde 2025-10-03 kl  08 43 10" src="https://github.com/user-attachments/assets/c6ad6507-bf37-40b3-9dc5-96ea91899b6d" />


- Klikk “Hent tilfeldig daglig leder” og noter fødselsnummer og organisasjonsnummer på virksomheten.
- Autentiser deg i Altinn og finn organisasjonsnummeret for underenheten — dette er arbeidsgiveren dere knytter testsykmeldte til i Dolly.


<img width="981"  alt="Skjermbilde 2025-10-03 kl  08 49 08" src="https://github.com/user-attachments/assets/c497a7a6-1735-4888-938a-776418a11c22" />








## Importere representant (Daglig leder) for testarbeidsgiver i Dolly

For at testarbeidsgiveren skal fungere med NAVs applikasjoner:



<img width=100% height=100% alt="Skjermbilde 2025-10-13 kl  07 41 23" src="https://github.com/user-attachments/assets/6bd3073c-6c23-414b-941e-751f41fcba39" />



Dolly: klikk «Finn person» og velg «Søk i Tenor (Test-Norge)».



<img width=100% height=100% alt="Skjermbilde 2025-10-13 kl  08 14 21" src="https://github.com/user-attachments/assets/00dc60e8-d592-4279-9dc5-0a5d8f11a933" />



Skriv inn fødselsnummer/D-nummer og klikk «Gå til treff».



< img width=100% height=100% alt="Skjermbilde 2025-10-13 kl  08 17 34" src="https://github.com/user-attachments/assets/7cbcb27a-916b-4cf7-83fa-774f4dfef074" />



Huk av personen og klikk «Importer 1 valgt person».



<img width="1578" alt="Skjermbilde 2025-10-13 kl  08 19 17" src="https://github.com/user-attachments/assets/3ae8d70c-d710-4bde-9e27-66e12bd242dc" />



Knytt personen til gruppen du opprettet, og klikk «Videre».



<img width="1448"  alt="Skjermbilde 2025-10-13 kl  08 21 04" src="https://github.com/user-attachments/assets/59aabd58-beef-4253-b4d2-16c673c49a1e" />



Kryss av “Har arbeidsforhold” under «Arbeid og inntekt», og klikk «Videre».



<img width="1578" alt="Skjermbilde 2025-10-13 kl  08 23 55" src="https://github.com/user-attachments/assets/8eccaac8-48b0-4d3d-8644-6542155cd2f5" />



Under «Arbeidsforhold» velger du “Skriv inn org.nr” og oppgir underenhetens organisasjonsnummer. Velg yrke og klikk «Videre».



<img width="1567"  alt="Skjermbilde 2025-10-13 kl  08 27 23" src="https://github.com/user-attachments/assets/b8a0e6a3-b800-47ee-9322-3abe43e70ef0" />




Huk av for miljøene Q1 og Q2, og trykk «Importer og opprett».



<img width="1567" alt="Skjermbilde 2025-10-13 kl  08 29 00" src="https://github.com/user-attachments/assets/1f0dc9e8-d712-4a95-8003-45ff0e96d783" />



Sjekk at personen ble opprettet korrekt.


## Opprette sykmeldte i Dolly
Nå kan du opprette testpersoner som sykmeldte:



<img width="1574" alt="Skjermbilde 2025-10-13 kl  11 02 00" src="https://github.com/user-attachments/assets/2626e323-9d04-4b3c-8fcb-987491f38a3f" />




- Velg gruppen du ønsker å opprette personer i, klikk «Opprett personer» → «Ny person».
- Velg “Identtype” (fnr eller dnr) og antall personer.
- Hvis du har en mal, kan du velge “Opprett fra mal” og velge mal fra nedtrekkslisten.
- Klikk «Videre».





<img width="989" alt="Skjermbilde 2025-10-13 kl  13 57 04" src="https://github.com/user-attachments/assets/9cf82396-1097-486d-b607-0dd9358a8637" />



I neste skjermbilde må du angi egenskaper for testpersonene. De tre obligatoriske feltene er:
- Arbeidsforhold (Aa-register) – “Har arbeidsforhold”
- A-ordningen (Inntektstub) – “Har inntekt”
- Ny sykmelding – kryss av under «Sykdom og skade»



Klikk på "Videre"



<img width="1159" alt="Skjermbilde 2025-10-13 kl  14 00 36" src="https://github.com/user-attachments/assets/47e034a1-0fa9-4b19-a865-60cd1ca8ec2c" />



Under «Arbeidsforhold» angir du organisasjonsnummeret til underenheten der den sykmeldte har sitt arbeidsforhold. Velg yrke.

Gå til seksjonen for "A-ordningen (Inntektstub)"



<img width="1158" alt="Skjermbilde 2025-10-13 kl  16 08 03" src="https://github.com/user-attachments/assets/dea05bca-889f-4b37-89d0-321f6c03bdfd" />


Under «A-ordningen (Inntektstub)»:
- Velg år/måned for siste rapporterte inntekt (typisk gjeldende måned).
- Angi hvor mange måneder bakover inntekten skal genereres (for eksempel 12 måneder).
- (Valgfritt) angi rapporteringstidspunkt.
- Velg “Skriv inn org.nr” og oppgi organisasjonsnummer.
- Angi inntekt i “BELØP” (samme beløp for alle måneder du oppretter).
- (Valgfritt) angi start/slutt for opptjening.





<img width="1158" alt="Skjermbilde 2025-10-13 kl  16 10 14" src="https://github.com/user-attachments/assets/28e16993-beb0-4c7b-8010-8691c8a67d26" />


Deretter går du til seksjonen for sykmelding:

Legg inn en eller flere perioder som sykmeldingen gjelder for.
OBS! Det kan være lurt å legge inn et sykefravær litt tilbake i tid. Dette fordi evt søknad om sykepenger først blir opprettet i etterkant av sykefraværet.  

Klikk på "Videre"

<img width="1158" alt="Skjermbilde 2025-10-13 kl  16 14 54" src="https://github.com/user-attachments/assets/51ddbee9-66cb-4488-887c-2de9cc8ea2ff" />



Velg miljøene Q1 og Q2, og klikk «Opprett».


Sjekk at testpersonene er opprettet som forventet.



## Sende sykmelding til arbeidsgiver
- Gå til [Ditt sykefravær](https://www.ekstern.dev.nav.no/syk/sykefravaer)
- Logg inn med “TestID på høyt nivå” og legg inn fødselsnummer for den sykmeldte du har opprettet i Dolly.
- Finn sykmeldingen, fyll ut eventuelle egenmeldingsdager, velg riktig arbeidsgiver og send sykmeldingen
- Sykmeldingen kan nå hentes via API.




## Opprette søknad
- Når sykmelding er sendt til arbeidsgiver, opprettes det automatisk en søknad i «Ditt sykefravær».
- Hent søknaden, fyll den ut og send den til arbeidsgiver.
- Dersom sykmeldingsperioden + egenmeldingsdager overstiger 16 dager, opprettes det en forespørsel om inntektsmelding.
- Søknaden kan nå hentes via API
- Forespørselen kan hentes via API og besvares med innsending av inntektsmeling via API.




## Se/sjekke forespørsel på Nav.no
- Logg inn som arbeidsgiver (fnr daglig leder) [Min side arbeidsgiver](https://arbeidsgiver.ekstern.dev.nav.no/min-side-arbeidsgiver) med “TestID på høyt nivå”.
- Forespørselen skal være synlig i saksoversikten. 

## Sende inn / hente inntektsmeldinger
- Du kan følge oppskriften over for å se / sjekke forespørsel på Nav.no og så besvare / sende inn inntektsmelding manuelt via skjemaet. 
Den manuelt innsendte inntektsmeldingen blir tilgjengelig for uthenting via API. 