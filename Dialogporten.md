### Dialogporten
Altinn-eventer som har sitt opphav fra dialoger i [Dialogporten](https://docs.altinn.studio/dialogporten/) vil inneholde dialog-IDen under feltet `resourceinstance`. 

Vi anbefaler å bruke dialogport-IDen i Altinn-eventet til å hente hele dialogen fra `https://platform.tt02.altinn.no/dialogporten/api/v1/enduser/dialogs/{{dialogId}}`, hvor man autentiserer seg med et systembruker-token med scopet `digdir:dialogporten`.

En dialogrespons kan se slik ut:
```
{
  "id": "01954204-a578-746c-b842-253ae7ee0432",
  "revision": "1ad9c781-b635-4374-a20d-ea3b8045dffd",
  "org": "nav",
  "serviceResource": "urn:altinn:resource:nav_sykepenger_inntektsmelding-nedlasting",
  "serviceResourceType": "genericaccessresource",
  "party": "urn:altinn:organization:identifier-no:315587336",
  "externalReference": "01951d86-5b14-7f87-b133-2000fbcc4b8e",
  "createdAt": "2025-02-26T11:29:15.6400590Z",
  "updatedAt": "2025-02-26T11:29:35.0529350Z",
  "status": "InProgress",
  "systemLabel": "Archive",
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
  "dialogToken": "**********",
  "transmissions": [
    {
      "id": "01954204-a577-74f9-990a-5ee628926854",
      "createdAt": "2025-02-26T11:29:15.6400590Z",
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
          "id": "01954204-a578-746c-b86f-3d86f995a318",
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
          "id": "01954204-a578-746c-b886-eee44f7b2f2e",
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
      "id": "01954204-d1c6-70fd-aee2-546a5b93007c",
      "createdAt": "2025-02-26T11:29:27.0849130Z",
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
      "id": "01954204-e0dd-7573-946c-4c7a4744599b",
      "createdAt": "2025-02-26T11:29:30.8471750Z",
      "isAuthorized": true,
      "extendedType": "MANGLER_ENDRINGAARSAK_INNTEKT",
      "relatedTransmissionId": "01954204-d1c6-70fd-aee2-546a5b93007c",
      "type": "Rejection",
      "sender": {
        "actorType": "ServiceOwner"
      },
      "content": {
        "title": {
          "value": [
            {
              "value": "Inntektsmelding ikke godkjent",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        },
        "summary": {
          "value": [
            {
              "value": "Vennligst send inn inntektsmelding for AKROBATISK PUS for perioden 03.09.2024 - 26.09.2024 på nytt.",
              "languageCode": "nb"
            }
          ],
          "mediaType": "text/plain"
        }
      }
    },
    {
      "id": "01954204-f14a-7062-9424-24a9421b6cbd",
      "createdAt": "2025-02-26T11:29:35.0529350Z",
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
      "id": "01954204-d22d-73ce-8373-268f59d42971",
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
  "seenSinceLastUpdate": [
    {
      "id": "01954205-b50d-7743-8c52-6d56756d24ac",
      "seenAt": "2025-02-26T11:30:25.1656660Z",
      "seenBy": {
        "actorType": "PartyRepresentative",
        "actorName": "DAGBOT ØDE",
        "actorId": "urn:altinn:person:identifier-ephemeral:bf16ee388a"
      },
      "isViaServiceOwner": false,
      "isCurrentEndUser": false
    },
    {
      "id": "0195711a-8707-72be-a282-62b00a3b2aaa",
      "seenAt": "2025-03-07T14:55:18.7912850Z",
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