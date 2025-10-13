## Bestille tilgang til Nav sin testdataapplikasjon Dolly

### Slik bestiller du tilgang til Dolly
1. Send inn organisasjonsnummeret på leverandøren av sluttbrukersystemet (hovedenhet)  til e-postadressen: dolly@nav.no

Team Dolly legger organisasjonsnummeret inn i en tabell i Dolly som er koblet til Altinn.

2. Når du har fått bekreftelse på at organisasjonsnummeret er registrert, må den som er Altinn-ansvarlig (eller den som har fått delegert dette ansvaret) logge seg inn i Altinn og gi hver enkelt relevant ansatt eller innleid person tilgang til tjenesten «NAVs Dolly for samarbeidspartnere».

3. Deretter kan du logge inn i Dolly via denne lenken: https://dolly.ekstern.dev.nav.no/login (logg inn med BankId)

4. Første gang du logger inn, blir du bedt om å fylle inn noen opplysninger. Dette gjøres bare én gang — ved senere innlogginger slipper du dette steget.



## Opprette gruppe i Dolly
Det kan være lurt å gruppere testpersonene du oppretter. Det gjør det enklere å holde orden.



<img width="964" height="359" alt="Skjermbilde 2025-10-13 kl  07 32 56" src="https://github.com/user-attachments/assets/1aab5c7f-de57-4cc7-b5cd-2dcf365c08bb" />



Klikk på "Ny gruppe", legg inn navn på gruppen og beskriv hensikten med gruppen. Klikk på "Opprett og gå til gruppe"




## Opprette testarbeidsgiver i altinn

Hvis dere ikke allerede har en arbeidsgiver i Altinn dere kan teste med, kan dere hente en tilfeldig arbeidsgiver i Altinn.

- URL: https://info.tt02.altinn.no og klikk på 
- Klikk på "Logg inn" og velg "TestId på høyt nivå"



<img width="581" height="893" alt="Skjermbilde 2025-10-03 kl  08 43 10" src="https://github.com/user-attachments/assets/c6ad6507-bf37-40b3-9dc5-96ea91899b6d" />



- Klikk på "Hent tilfeldig daglig leder" og noter ned fnr på daglig leder, orgnummer på virksomhet



<img width="981" height="394" alt="Skjermbilde 2025-10-03 kl  08 49 08" src="https://github.com/user-attachments/assets/c497a7a6-1735-4888-938a-776418a11c22" />



- Klikk på "Autentiser"

Inne på Altinn-siden må du finne orgnummer til underenheten til virksomheten du har logget inn på. Det er dette orgnummeret som vil være arbeidsgiveren du skal knytte testsykmeldte til i Dolly.

## Importere representant (Daglig leder) for testarbeidsgiver i Dolly

For at testarbeidsgiveren dere bruker skal fungere med NAVs applikasjoner, må den som er registrert som daglig leder for testarbeidsgiveren importeres i Dolly.



<img width="1217" height="332" alt="Skjermbilde 2025-10-13 kl  07 41 23" src="https://github.com/user-attachments/assets/6bd3073c-6c23-414b-941e-751f41fcba39" />



Klikk på "Finn person" i topp-menyen, og velg "Søk i Tenor (Test-Norge)".



<img width="1658" height="513" alt="Skjermbilde 2025-10-13 kl  08 14 21" src="https://github.com/user-attachments/assets/00dc60e8-d592-4279-9dc5-0a5d8f11a933" />



Legg inn fnr/dnr på personen i feltet "Fødselsnummer/D-nummer" og klikk på "Gå til treff" knappen på venstre side.



<img width="1665" height="584" alt="Skjermbilde 2025-10-13 kl  08 17 34" src="https://github.com/user-attachments/assets/7cbcb27a-916b-4cf7-83fa-774f4dfef074" />



Huk av personen som du skal importere, og klikk på knappen "Importer 1 valgt person"



<img width="1578" height="550" alt="Skjermbilde 2025-10-13 kl  08 19 17" src="https://github.com/user-attachments/assets/3ae8d70c-d710-4bde-9e27-66e12bd242dc" />



Koble deretter personen til gruppen du har opprettet tidligere, og klikk på "Videre"



<img width="1448" height="1232" alt="Skjermbilde 2025-10-13 kl  08 21 04" src="https://github.com/user-attachments/assets/59aabd58-beef-4253-b4d2-16c673c49a1e" />



Nå kan du legge inn egenskaper på personen du skal importere. Det viktigste er at du krysser av for "Har arbeidsforhold" under "Arbeid og inntekt". Klikk på "Videre"



<img width="1578" height="738" alt="Skjermbilde 2025-10-13 kl  08 23 55" src="https://github.com/user-attachments/assets/8eccaac8-48b0-4d3d-8644-6542155cd2f5" />



Under "Arbeidsforhold" velger du "Skriv inn org.nr" og legg inn organisasjonsnummeret på underenheten til testarbeidsgiveren du har opprettet tidligere. Velg "Yrke" og klikk deretter på "Videre"



<img width="1567" height="738" alt="Skjermbilde 2025-10-13 kl  08 27 23" src="https://github.com/user-attachments/assets/b8a0e6a3-b800-47ee-9322-3abe43e70ef0" />




Du skal importere testpersonen til miljøene Q1 og Q2. Huk av for disse og klikk deretter på "Importer og opprett".



<img width="1567" height="607" alt="Skjermbilde 2025-10-13 kl  08 29 00" src="https://github.com/user-attachments/assets/1f0dc9e8-d712-4a95-8003-45ff0e96d783" />



Sjekk at personen ble opprettet ok.


## Opprette sykmeldte i Dolly
I dolly kan du nå fritt opprette sykmeldte personer.



<img width="1574" height="916" alt="Skjermbilde 2025-10-13 kl  11 02 00" src="https://github.com/user-attachments/assets/2626e323-9d04-4b3c-8fcb-987491f38a3f" />




Velg gruppen du ønsker å opprette personer i, og klikk på "Opprett personer", "Ny person", velg "Identtype" (fnr/dnr) og antall personer du ønsker å opprette. Hvis du tidligere har laget en mal, kan du knytte bestillingen til denne ved å velge "Opprett fra mal" og deretter aktuell mal fra nedtrekkslisten.

Klikk på "Videre"



<img width="989" height="812" alt="Skjermbilde 2025-10-13 kl  13 57 04" src="https://github.com/user-attachments/assets/9cf82396-1097-486d-b607-0dd9358a8637" />



I neste bilde skal du legge inn egenskaper til de sykmeldte personene du oppretter. Det er tre ting du må ha med på testpersonene du oppretter (resten er valgfritt):
- Arbeidsforhold (Aa-reg) - Har arbeidsforhold (Under "Arbeid og inntekt")
- A-ordningen (Inntektstub) - Har inntekt (Under "Arbeid og inntekt")
- Har ny sykmelding (Under "Sykdom og skade")


Klikk på "Videre"



<img width="1559" height="982" alt="Skjermbilde 2025-10-13 kl  14 00 36" src="https://github.com/user-attachments/assets/47e034a1-0fa9-4b19-a865-60cd1ca8ec2c" />



Under "Arbeidsforhold" velger du "Skriv inn org.nr" i menyen over, og skriver inn org.nr på underenheten der den sykmeldte har arbeidsforholdet sitt. Legg inn et valgfritt yrke fra nedtrekksmenyen for yrker.

Gå til seksjonen for "A-ordningen (Inntektstub)"



<img width="1558" height="649" alt="Skjermbilde 2025-10-13 kl  16 08 03" src="https://github.com/user-attachments/assets/dea05bca-889f-4b37-89d0-321f6c03bdfd" />



- Velg måned for siste rapporte inntekt (vanligvis gjeldende måned) i feltet "ÅR/MÅNED"
- Velg antall måneder fra dagens dato og bakover det skal rapporteres inntekt for i feltet "GENERER X MND TILBAKE I TID" (i eksempelet er det satt opp 12 med/et år)
- Legg inn rapporteringstidspunkt (valgfritt)
- Velg "Skriv inn org.nr"
- Legg inn inntekt i feltet "BELØP" (dette vil gi lik inntekt i alle månedene definert i "GENERER X MND TILBAKE I TID")
- Legg inn opptjening start slutt (valgfritt)

Gå videre til seksjonen for "Sykmelding"



<img width="1558" height="391" alt="Skjermbilde 2025-10-13 kl  16 10 14" src="https://github.com/user-attachments/assets/28e16993-beb0-4c7b-8010-8691c8a67d26" />



Legg inn en eller flere perioder sykmeldingen skal gjelde for.

Klikk på "Videre"



<img width="1558" height="1081" alt="Skjermbilde 2025-10-13 kl  16 14 54" src="https://github.com/user-attachments/assets/4daa0dfc-5597-
4869-aa94-7560da939bc8" />




Velg milj Q1 og Q2 og klikk på opprettet.


Sjekk at testpersonene opprettes ok.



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

