### Flyt for vellykket innsending av inntektsmelding
```mermaid
sequenceDiagram
    participant LPS
    box rgba(255,192,203,0.4) Nav
        participant SykepengerAPI as Sykepenger API
        participant Backend
        participant Saksbehandling as Saksbehandlingssystem
    end

    
    LPS->>SykepengerAPI: Hent sykmeldinger
    activate SykepengerAPI
    SykepengerAPI-->>LPS:⠀
    deactivate SykepengerAPI

    LPS->>SykepengerAPI: Hent sykepengesøknader
    activate SykepengerAPI
    SykepengerAPI-->>LPS:⠀
    deactivate SykepengerAPI
    
    Saksbehandling->>SykepengerAPI: Ny forespørsel om inntektsmelding
    activate SykepengerAPI
    LPS->>SykepengerAPI: Hent forespørsler
    SykepengerAPI-->>LPS: ⠀
    deactivate SykepengerAPI
    
    LPS->>SykepengerAPI: Send inntektsmelding
    activate SykepengerAPI
    SykepengerAPI->>SykepengerAPI: Enkel validering
    SykepengerAPI-->>LPS: Innsending vellykket
    
    activate Backend
    SykepengerAPI->>+Backend:
    deactivate SykepengerAPI
    Backend->>Backend: Forretningsvalidering
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>LPS: Status MOTTATT
    deactivate SykepengerAPI
    Backend->>Saksbehandling: Inntektsmelding godtatt

    activate Saksbehandling
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    
    activate SykepengerAPI
    Backend->>SykepengerAPI: Inntektsmelding godtatt
    deactivate Backend
    SykepengerAPI->>SykepengerAPI: Oppdater status
    deactivate SykepengerAPI
    
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>-LPS: Status GODKJENT
    
    LPS->>+SykepengerAPI: Hent forespørsel
    SykepengerAPI-->>-LPS: Status BESVART
    
    deactivate Saksbehandling
```

### Flyt for feilende (etterfulgt av vellykket) innsending av inntektsmelding
```mermaid
sequenceDiagram
    participant LPS
    box rgba(255,192,203,0.4) Nav
        participant SykepengerAPI as Sykepenger API
        participant Backend
        participant Saksbehandling as Saksbehandlingssystem
    end

    LPS->>SykepengerAPI: Hent sykmeldinger
    activate SykepengerAPI
    SykepengerAPI-->>LPS:⠀
    deactivate SykepengerAPI

    LPS->>SykepengerAPI: Hent sykepengesøknader
    activate SykepengerAPI
    SykepengerAPI-->>LPS:⠀
    deactivate SykepengerAPI
    
    Saksbehandling->>SykepengerAPI: Ny forespørsel om inntektsmelding
    activate SykepengerAPI
    LPS->>SykepengerAPI: Hent forespørsler
    SykepengerAPI-->>LPS: ⠀
    deactivate SykepengerAPI
    
    LPS->>SykepengerAPI: Send inntektsmelding
    activate SykepengerAPI
    SykepengerAPI->>SykepengerAPI: Enkel validering
    SykepengerAPI-->>LPS: Innsending vellykket
    
    activate Backend
    SykepengerAPI->>+Backend:
    deactivate SykepengerAPI
    Backend->>Backend: Forretningsvalidering
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>LPS: Status MOTTATT
    deactivate SykepengerAPI
    

    Backend->>SykepengerAPI: Inntektsmelding ikke godtatt
    activate SykepengerAPI
    deactivate Backend
    SykepengerAPI->>SykepengerAPI: Oppdater status
    deactivate SykepengerAPI
    
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>-LPS: Status FEILET
    
    LPS->>+SykepengerAPI: Hent forespørsel
    SykepengerAPI-->>-LPS: Status AKTIV
        LPS->>SykepengerAPI: Send inntektsmelding
    activate SykepengerAPI
    SykepengerAPI->>SykepengerAPI: Enkel validering
    SykepengerAPI-->>LPS: Innsending vellykket
    
    activate Backend
    SykepengerAPI->>+Backend:
    deactivate SykepengerAPI
    Backend->>Backend: Forretningsvalidering
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>LPS: Status MOTTATT
    deactivate SykepengerAPI
    Backend->>Saksbehandling: Inntektsmelding godtatt

    activate Saksbehandling
    Saksbehandling->>Saksbehandling: Saksbehandling starter
    
    
    Backend->>SykepengerAPI: Inntektsmelding godtatt
    activate SykepengerAPI
    deactivate Backend
    SykepengerAPI->>SykepengerAPI: Oppdater status
    deactivate SykepengerAPI
    
    LPS->>+SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>-LPS: Status GODKJENT
    
    LPS->>+SykepengerAPI: Hent forespørsel
    SykepengerAPI-->>-LPS: Status BESVART
    
    deactivate Saksbehandling
```