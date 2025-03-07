### Altinn-eventer
Etter å ha opprettet en systembruker for en ny kunde, anbefaler vi å sette opp et abonnement på Altinn-eventer for denne kunden. Dette er for å kunne motta hendelser fra Nav maskinelt når det f.eks. har kommet inn en sykmelding eller Nav har behov for inntektsmelding. Da vil Nav poste dialoger og oppdateringer på dialoger til Dialogporten, som vil generere Altinn-eventer som et lønns- og personalsystem kan konsumere.

For å sette opp et abonnement på hendelser i Altinn må man autentisere seg med et systembruker-token for scopet `altinn:events.subscribe` og gjøre en POST til `https://platform.tt02.altinn.no/events/api/v1/subscriptions`. I requesten spesifiserer man hvilket endepunkt man ønsker å motta eventer på, hvilken Altinn-ressurs man skal motta eventer på og for hvilken organisasjon. Under er et eksempel på hvordan en slik abonnement-request kan se ut:

```
{
  "endPoint": "https://lps-system.no/endepunkt-for-mottak-av-altinn-eventer",
  "resourceFilter": "urn:altinn:resource:nav_sykepenger_inntektsmelding-nedlasting",
  "subjectFilter": "/organisation/{{kundens orgnr}}"
}
```
### Dialogporten