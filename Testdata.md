## Bestille tilgang til Nav sin testdataapplikasjon Dolly

### Slik bestiller du tilgang til Dolly
1. Send inn organisasjonsnummeret til e-postadressen:
Team Dolly legger organisasjonsnummeret inn i en tabell i Dolly som er koblet til Altinn.
2. Når du har fått bekreftelse på at organisasjonsnummeret er registrert, må den som er Altinn-ansvarlig (eller den som har fått delegert dette ansvaret) logge seg inn i Altinn og gi hver enkelt relevant ansatt eller innleid person tilgang til tjenesten «NAVs Dolly for samarbeidspartnere».
3. Deretter kan du logge inn i Dolly via denne lenken: https://dolly.ekstern.dev.nav.no/login (logg inn med BankId)
4. Første gang du logger inn, blir du bedt om å fylle inn noen opplysninger. Dette gjøres bare én gang — ved senere innlogginger slipper du dette steget.

## Opprette gruppe i Dolly
Det kan være lurt å gruppere testpersonene du oppretter. Det gjør det enklere å holde orden.

<img width="964" height="359" alt="Skjermbilde 2025-10-13 kl  07 32 56" src="https://github.com/user-attachments/assets/1aab5c7f-de57-4cc7-b5cd-2dcf365c08bb" />


Klikk på "Ny gruppe", legg inn navn på gruppen og beskriv hensikten med gruppen. Klikk på "Opprett og gå til gruppe"

### 

## Opprette testarbeidsgiver i altinn

Hvis dere ikke allerede har en arbeidsgiver i Altinn dere kan teste med, kan dere hente en tilfeldig arbeidsgiver i Altinn.

- URL: https://info.tt02.altinn.no og klikk på 
- Klikk på "Logg inn" og velg "TestId på høyt nivå"

<img width="581" height="893" alt="Skjermbilde 2025-10-03 kl  08 43 10" src="https://github.com/user-attachments/assets/c6ad6507-bf37-40b3-9dc5-96ea91899b6d" />

- Klikk på "Hent tilfeldig daglig leder" og noter ned fnr på daglig leder, orgnummer på virksomhet

<img width="981" height="394" alt="Skjermbilde 2025-10-03 kl  08 49 08" src="https://github.com/user-attachments/assets/c497a7a6-1735-4888-938a-776418a11c22" />


- Klikk på "Autentiser"

Inne på Altinn-siden må du finne orgnummer til underenheten til virksomheten du har logget inn på. Det er dette orgnummeret som vil være arbeidsgiveren du skal knytte testsykmeldte til i Dolly.

## Importere representant for testarbeidsgiver i Dolly
For at testarbeidsgiveren dere bruker skal fungere med NAVs applikasjoner, må den som er registrert som daglig leder for testarbeidsgiveren importeres i Dolly.
<img width="1217" height="332" alt="Skjermbilde 2025-10-13 kl  07 41 23" src="https://github.com/user-attachments/assets/6bd3073c-6c23-414b-941e-751f41fcba39" />

Klikk på "Finn person" i topp-menyen, og velg "Søk i Tenor (Test-Norge)".


## Opprette sykmeldte i Dolly

## Sende sykmelding til arbeidsgiver
- URL: https://www.ekstern.dev.nav.no/syk/sykefravaer
- Logg på med "Ditt sykefravær" med "TestID på høyt nivå" og legg inn fnr for den sykmeldte du har opprettet i Dolly
- Hent opp sykmeldingen, fyll ut eventuelle egenmeldingsdager, hent opp riktig arbeidsgiver og send sykmelding
- Sykmeldingen kan hentes via API


## Opprette søknad
- Når du har sendt sykmelding til arbeidsgiver opprettes det automatisk en søknad på "Ditt sykefravær"
- Hent opp søknaden og fyll den ut
- Søknaden sendes til arbeidsgiver og dersom egenmeldingsdager + sykmeldingsperiode overstiger 16 dager, sendes/tilgjengliggjøres det en forespørsel om inntektsmelding
- Søknaden kan hentes via API
- Forespørselen kan hentes via API og besvares med innsending av inntektsmeling via API.


## Se/sjekke forespørsel på Nav.no
Du kan sjekke at det ligger en forespørsel på nav.no ved å logge deg inn på arbeidsgiversiden på nav.no.
- URL:https://arbeidsgiver.ekstern.dev.nav.no/min-side-arbeidsgiver/
- Logg på med "TestId på nivå høyt" og legg inn fnr for daglig leder
- Forespørselen ligger tilgjengelig i saksoversikten