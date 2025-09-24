### Swagger API Spesifikasjon

[https://sykepenger-api.ekstern.dev.nav.no/swagger](https://sykepenger-api.ekstern.dev.nav.no/swagger)
 


### Hvordan importere API i Postman

1.  Trykk på import, kopier inn URL til vår OpenAPI:  
https://sykepenger-api.ekstern.dev.nav.no/swagger/documentation.yaml

2.  Etter Postman importerer alle API endepunktene trykk import for å legge dem til som en collection. 


### Hvordan hente maskinporten tokens automatisk i Postman
Ved å legge til et pre-request script kan Postman automatisk hente Maskinporten tokens før hvert API-kall. Da slipper man å håndtere autentisering manuelt.

> [!IMPORTANT]  
> Krever [ny versjon av postman (>11.42.5)](https://www.postman.com/downloads/) som støtter importering av NPM moduler. Sjekk `Settings > About > Version`.


1.  Trykk øverst i collection som bruker APIet (f.eks. `Sykepenger inntektsmelding lps API`) og naviger til `scripts > pre-request`


2.  Kopier og lim inn [postman pre-request maskinporten token script](https://raw.githubusercontent.com/navikt/arbeidsgiver-sykemelding-api-katalog/refs/tags/1.0.0/postman/pre_request_script_maskinporten_token.js). Husk å lagre (`CTRL/CMD + S`)

3.  Scriptet krever variabler satt i enviroment. Nedlast [postman-example-enviroment](https://github.com/navikt/arbeidsgiver-sykemelding-api-katalog/releases/download/1.0.0/maskinporten_token.postman_environment.json). Trykk import og legg til filen. 

4. I venste fane velg `Enviroments > arbeidsgiver-sykepenger-api`. Sett den til aktiv ved å trykke på check ikonet.

5. Fyll inn data i feltene: `customerOrgnr`, `MASKINPORTEN_KID`, `MASKINPORTEN_CLIENT_ID` og `MASKINPORTEN_PRIVATE_KEY`

https://github.com/user-attachments/assets/9be5a617-8102-4910-ba18-65a5ed5e6551


<br>
<br>

### Sekvensdiagram - Happy case
![image](https://github.com/user-attachments/assets/e85ecb66-dd26-4226-a86b-afeb66e2e6a9)

<br>
<br>

### Flytskjema 
[Flytskjema SykepengerAPI_2025-08-05_12-05-54.pdf](https://github.com/user-attachments/files/21599237/Flytskjema.SykepengerAPI_2025-08-05_12-05-54.pdf)

## Bruk av løpenr og paginering i API-et

Feltet `loepenr` brukes i API-et for å identifisere hver enkelt post og muliggjøre effektiv paginering. Dette feltet har følgende egenskaper:

* løpenr er unik for hver post.

* API-et returnerer liste-resultater sortert stigende etter løpenr.

* Maksimalt 1000 poster returneres per kall. Dersom det finnes flere enn 1000 resultater, vil API-et legge til headeren `X-Warning-limit-reached` i responsen.

### Feltet `fraLoepenr` – for paginering

For alle tjenester som returnerer lister, er det nå lagt til et nytt input-felt: `fraLoepenr`.

###  Hvordan fungerer fraLoepenr?

Når du kaller API-et uten å sende inn `fraLoepenr`, vil det returnere de første opptil 1000 postene, sortert stigende på løpenr.

Dersom det finnes flere enn 1000 poster, må du bruke paginering for å hente resten. I slike tilfeller vil API-et legge til headeren `X-Warning-limit-reached` i responsen.

**For å hente neste side med data:**

* Finn det siste løpenr fra forrige respons.

* Send dette inn som verdi i fraLoepenr i neste kall.

Dette gjør at API-et returnerer de neste opptil 1000 postene med løpenr større enn verdien du sendte inn.
