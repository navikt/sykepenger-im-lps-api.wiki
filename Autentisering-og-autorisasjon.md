Dette er en tilpasset utgave av [guiden på Altinn docs](https://docs.altinn.studio/nb/authentication/guides/systemauthentication-for-systemproviders/) som beskriver hvordan sluttbrukersystemer (f.eks. lønns- og personalsystemer) kan 
1. Registrere systemet sitt i Altinn.
2. Opprette systembrukerforespørsel på vegne av sluttbrukeren.
3. Autentisere seg som systembrukeren til sluttbrukeren.

Alle disse tre stegene må utføres før et lønns- og personalsystem kan gjøre kall mot Nav sitt inntektsmelding-API for sykepenger. Steg 1 må gjøres én gang per lønns- og personalsystem, steg 2 må gjøres én gang per nye sluttbruker, mens steg 3 må gjøres hver gang lønns- og personalsystemet skal kalle inntektsmelding-APIet.

### 1. Registrer systemet i Altinn
Dette gjøres én gang per nye lønns- og personalsystem, og er derfor enklest å gjøre fra Postman, CURL eller liknende.

For å få lov til å registrere et system i Altinn må man autentisere seg med et Maskinporten-token for scopet `altinn:authentication/systemregister.write`. For å få tilgang til dette scopet for sin LPS-leverandørorganisasjon må man ta kontakt med Altinn/Digdir (f.eks. via servicedesk@altinn.no).

For å hente et Maskinporten-token for `altinn:authentication/systemregister.write`-scopet trenger man først en Maskinporten-klient. I testmiljøet kan dette opprettes gjennom å logge inn på https://onboarding.test.maskinporten.no/ og opprette en klient med de scopene man trenger.

---
**NOTE**
(For å gjøre livet enklere anbefaler vi å legge til alle de scopene man vil trenge når man først oppretter en Maskinporten-klient: `altinn:authentication/systemregister.write`, `altinn:authentication/systemuser.request.write`, `altinn:authentication/systemuser.request.read`, `nav:helse/im.read`, `altinn:events.subscribe` og `digdir:dialogporten`)
---

Etter at man har hentet Maskinporten-token med Maskinporten-klienten, anbefaler vi å veksle dette inn til et Altinn-token med GET til `https://platform.tt02.altinn.no/authentication/api/v1/exchange/maskinporten`. Vår erfaring er at denne vekslingen er nødvendig for å utføre deler av operasjonene beskrevet i denne guiden, mens andre deler klarer seg med Maskinporten-tokenet.

Selve registreringen av systemet gjøres med en POST til `https://platform.tt02.altinn.no/authentication/api/v1/systemregister/vendor/` hvor man bruker Altinn-tokenet for å autentisere seg. Se API-dokumentasjonen til Altinn [her](https://docs.altinn.studio/nb/api/authentication/spec/#/SystemRegister/post_systemregister_vendor).

I POST-requesten spesifiserer man hvilke rettigheter systemet trenger for å fungere. For Nav sitt inntektsmelding-API for sykepenger så spesifiserer man lesetilgang til ressursen `nav_sykepenger_inntektsmelding-nedlasting`.

Eksempel-request fra da Nav registrerte sin test-LPS, Tigersys:
```
{
  "id": "315339138_tigersys",
  "vendor": {
    "id": "0192:315339138"
  },
  "name": {
    "en": "Tigersys",
    "nb": "Tigersys",
    "nn": "Tigersys"
  },
  "description": {
    "en": "Tigersys is good stuff",
    "nb": "Tigersys er bra",
    "nn": "Tigersys er morosamt"
  },
  "rights": [
    {
      "action": "read",
      "resource": [
        {
          "value": "nav_sykepenger_inntektsmelding-nedlasting",
          "id": "urn:altinn:resource"
        }
      ]
    }
  ],
  "allowedRedirectUrls": [ "https://hag-lps-api-client.ekstern.dev.nav.no/velkommen" ],
  "clientId": [ "???" ]
}
```


### 2. Opprett systembrukerforespørsel på vegne av sluttbrukeren
Dette gjøres én gang per nye sluttbruker (kunde) i lønns- og personalsystemet, og er derfor mest hensiktsmessig å gjøre i programvarekoden til lønns- og personalsystemet.

For å få lov til å opprette en systembrukerforespørsel på vegne av sluttbrukeren må man autentisere seg med et Maskinporten-token for scopet `altinn:authentication/systemuser.request.write`. For å få tilgang til dette scopet for sin LPS-leverandørorganisasjon må man ta kontakt med Altinn/Digdir (f.eks. via servicedesk@altinn.no).

Systembrukerforespørselen opprettes med en POST til `https://platform.tt02.altinn.no/authentication/api/v1/systemuser/request/vendor/`.
Autentisering foregår likt som for [1. Registrer systemet i Altinn](https://github.com/navikt/sykepenger-im-lps-api/wiki/Autentisering-og-autorisasjon#1-registrer-systemet-i-altinn), men denne gangen med `altinn:authentication/systemuser.request.write`-scopet. Se API-dokumentasjonen til Altinn [her](https://docs.altinn.studio/nb/api/authentication/spec/#/RequestSystemUser/post_systemuser_request_vendor).

I requesten setter man en redirect-url som sluttbrukeren blir sendt tilbake til etter at han har godkjent forespørselen om systemtilgang i Altinn. I responsen får man en bekreftelses-url som man kan sende sluttbrukeren videre til. Sluttbruker vil da måtte logge seg på i Altinn og bekrefte at lønns- og personalsystemet får systemtilgang.

_NB: Bekreftelses-urlen kommer kun første gang man oppretter systembrukerforespørselen (dersom man gjør samme kall en gang til vil den ikke være en del av responsen). For å hente bekreftelses-urlen på nytt kan man gjøre en GET til `https://platform.tt02.altinn.no/authentication/api/v1/systemuser/request/vendor/{requestId}`, som krever et Altinn-token med scopet `altinn:authentication/systemuser.request.read`._ 

Eksempel-request for registrering av en ny sluttbruker i Nav sin test-LPS, Tigersys:
```
{
  "systemId": "315339138_tigersys",
  "partyOrgNo": "310385980",
  "rights": [
    {
      "action": "write",
      "resource": [
        {
          "value": "nav_sykepenger_inntektsmelding-nedlasting",
          "id": "urn:altinn:resource"
        }
      ]
    }
  ],
  "redirectUrl": "https://hag-lps-api-client.ekstern.dev.nav.no/velkommen",
}
```

### 3. Autentiser med systembrukeren til sluttbrukeren
Dette gjøres hver gang man vil gjøre kall til Nav sitt inntektsmelding-API (hvis man allerede har et gyldig systembrukertoken for sluttbrukeren man handler på vegne av, kan man bruke det helt til det utløper).

For å hente et Maskinporten-token for systembrukeren, må man legge til en ekstra systembruker-claim når man henter tokenet med Maskinporten-klienten. Les mer om Maskinporten-token for systembruker i Digdir sin dokumentasjon [her](https://docs.digdir.no/docs/Maskinporten/maskinporten_func_systembruker). For å kunne kalle inntektsmelding-APIet for sykepenger må man hente ut token for scopet `nav:helse/im.read`. 

Sånn kan JSON Web Token-claimene se ut når man henter systembruker-token for en sluttbruker i Nav sin test-LPS, Tigersys:
```
{
  "aud" : "https://test.maskinporten.no/",
    "authorization_details" : [ {
    "systemuser_org" : {
      "authority" : "iso6523-actorid-upis",
      "ID" : "0192:310385980"
    },
    "type" : "urn:altinn:systemuser"
  } ],
  "scope" : "nav:helse/im.read",
  "iss" : "fc9a8287-e7cb-45e5-b90e-123048d32d85",
  "exp" : 1718124835,
  "iat" : 1718124715,
  "jti" : "89365ecd-772b-4462-a4de-ac36af8ef3e2"
}
```

