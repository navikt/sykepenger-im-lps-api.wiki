```mermaid
sequenceDiagram
    participant LPS
    box rgba(255,192,203,0.4) Nav
        participant SykepengerAPI as Sykepenger API
        participant Backend
        participant Saksbehandling as Saksbehandlingssystem
    end

    LPS->>SykepengerAPI: Hent sykmeldinger
    SykepengerAPI-->>LPS: 
    LPS->>SykepengerAPI: Hent sykepengesøknader
    SykepengerAPI-->>LPS: 
    
    Saksbehandling->>SykepengerAPI: Ny forespørsel om inntektsmelding
    LPS->>SykepengerAPI: Hent forespørsler
    SykepengerAPI-->>LPS: 
    
    LPS->>SykepengerAPI: Send inntektsmelding
    SykepengerAPI->>SykepengerAPI: Enkel validering
    SykepengerAPI-->>LPS: Innsending vellykket
    SykepengerAPI->>Backend:
    Backend->>Backend: Forretningsvalidering
    
    LPS->>SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>LPS: Status MOTTATT
    Backend->>Saksbehandling:
    Saksbehandling->>Saksbehandling: Inntektsmelding mottatt – Saksbehandling starter
    Backend->>SykepengerAPI:
    
    SykepengerAPI->>SykepengerAPI: Oppdater status
    LPS->>SykepengerAPI: Hent inntektsmelding
    SykepengerAPI-->>LPS: Status GODKJENT
    LPS->>SykepengerAPI: Hent forespørsel
    SykepengerAPI-->>LPS: Status BESVART
```