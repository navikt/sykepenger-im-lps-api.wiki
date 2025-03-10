Altinn-eventer som har sitt opphav fra dialoger i [Dialogporten](https://docs.altinn.studio/dialogporten/) vil inneholde dialog-IDen under feltet `resourceinstance`. Se [Abonnement på Altinn-eventer](https://github.com/navikt/sykepenger-im-lps-api/wiki/Abonnement-p%C3%A5-Altinn%E2%80%90eventer) for hvordan man kan sette opp abonnement på Altinn-eventer.

Vi anbefaler å bruke dialogport-IDen i Altinn-eventet til å hente hele dialogen fra `https://platform.tt02.altinn.no/dialogporten/api/v1/enduser/dialogs/{{dialogId}}`, hvor man autentiserer seg med et systembruker-token med scopet `digdir:dialogporten`.

En dialogrespons kan se slik ut:
```
{
  "id": "01957150-9bbe-71b3-a61a-c7d05a778652",
  "revision": "078c5af9-d128-4900-848d-d49d886e0081",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_sykepenger_inntektsmelding-nedlasting",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:315587336",
  "externalReference": "01951d86-5b14-7f87-b133-2000fbcc4b8e",
  "createdAt": "2025-03-07T15:54:23.0387280Z",
  "updatedAt": "2025-03-07T15:54:36.8319110Z",
  "status": "InProgress",
  "systemLabel": "Default",
  "content": {
    "title": {
      "value": [
        {
          "value": "Sykepenger for AKROBATISK PUS (f. 054494)",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    },
    "summary": {
      "value": [
        {
          "value": "Sykmeldingsperiode 03.09.2024 - 26.09.2024",
          "languageCode": "nb"
        }
      ],
      "mediaType": "text/plain"
    }
  },
  "dialogToken": "***********",
  "transmissions": [
    {
      "id": "01957150-9bbd-75d4-a70f-c31a4e777cc0",
      "createdAt": "2025-03-07T15:54:23.0387280Z",
      "isAuthorized": true,
      "type": "Information",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "content": {
        "title": {
          "value": [
            {
              "value": "Sykmelding",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "Sykmelding for AKROBATISK PUS 03.09.2024 - 26.09.2024",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      },
      "attachments": [
        {
          "id": "01957150-9bbe-71b3-a65e-7944bc66d66d",
          "displayName": [
            {
              "value": "Sykmelding AKROBATISK PUS 03.09.2024 - 26.09.2024.html",
              "languageCode": "nb"
            }
          ],
          "urls": [
            {
              "url": "https://arbeidsgiver.intern.dev.nav.no/im-dialog/8e1ac9cc-34d4-4342-b865-3fb5fe9b154c",
              "mediaType": "application/pdf",
              "consumerType": "Gui"
            }
          ]
        },
        {
          "id": "01957150-9bbe-71b3-a67c-0ea4b35290b0",
          "displayName": [
            {
              "value": "Sykmelding AKROBATISK PUS 03.09.2024 - 26.09.2024.json",
              "languageCode": "nb"
            }
          ],
          "urls": [
            {
              "url": "https://arbeidsgiver.intern.dev.nav.no/im-dialog/8e1ac9cc-34d4-4342-b865-3fb5fe9b154c",
              "mediaType": "application/pdf",
              "consumerType": "Api"
            }
          ]
        }
      ]
    },
    {
      "id": "01957150-b959-7657-a7ea-deddae81ab63",
      "createdAt": "2025-03-07T15:54:30.7654150Z",
      "isAuthorized": true,
      "type": "Request",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "content": {
        "title": {
          "value": [
            {
              "value": "Nav trenger inntektsmelding",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "AKROBATISK PUS har søkt om sykepenger for perioden 03.09.2024 - 26.09.2024 og vi trenger inntektsmelding for å behandle søknaden.",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      }
    },
    {
      "id": "01957150-d19d-74d4-8e05-15e0837f044b",
      "createdAt": "2025-03-07T15:54:36.8319110Z",
      "isAuthorized": true,
      "type": "Acceptance",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "content": {
        "title": {
          "value": [
            {
              "value": "Inntektsmelding godkjent",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "Innsendt inntektsmelding for AKROBATISK PUS for perioden 03.09.2024 - 26.09.2024 er mottatt og godkjent.",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      }
    }
  ],
  "guiActions": [
    {
      "id": "01957150-b9ed-75af-81c9-9ca5bcb1c0a3",
      "action": "read",
      "url": "https://arbeidsgiver.intern.dev.nav.no/im-dialog/8e1ac9cc-34d4-4342-b865-3fb5fe9b154c",
      "isAuthorized": true,
      "isDeleteDialogAction": false,
      "priority": "Primary",
      "httpMethod": "GET",
      "title": [
        {
          "value": "Gå til inntektsmeldingskjema på nav.no",
          "languageCode": "nb"
        }
      ]
    }
  ],
  "apiActions": [
    {
      "id": "01957150-b9ed-75af-81c5-a1ba9a2c75e7",
      "action": "write",
      "isAuthorized": true,
      "endpoints": [
        {
          "id": "01957150-b9ed-75af-81c8-29ee50a8f6fc",
          "url": "https://sykepenger-im-lps-api.ekstern.dev.nav.no/v1/inntektsmelding",
          "httpMethod": "POST",
          "documentationUrl": "https://sykepenger-im-lps-api.ekstern.dev.nav.no/swagger",
          "deprecated": false
        }
      ]
    }
  ],
  "seenSinceLastUpdate": [
    {
      "id": "01957151-696d-7574-945a-fede299d83c5",
      "seenAt": "2025-03-07T15:55:15.6934490Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorName": "System User",
        "actorId": "urn:altinn:systemuser:9e7b0af1-74d3-450a-8683-d100b54a0315"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": true
    }
  ]
}
```