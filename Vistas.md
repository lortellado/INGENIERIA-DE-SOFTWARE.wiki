# Vistas Arquitectónicas

En esta página reunimos las vistas **finales** de la arquitectura, después de las cuatro iteraciones de ADD. Cada vista indica en qué iteración se definió o se modificó, para poder seguir su evolución.

| Vista | Tipo | Qué muestra | Iteraciones |
|---|---|---|---|
| Módulos: capas de un servicio | Módulos | Organización interna de cada microservicio | [It2](Iteracion-2), actualizada en [It3](Iteracion-3) |
| Módulos: servicios de ingesta | Módulos | Parsers, adaptadores y validación | [It4](Iteracion-4) |
| Modelo de dominio | Módulos (clases) | Entidades del negocio y sus relaciones | [It2](Iteracion-2), actualizado en [It4](Iteracion-4) |
| Componentes y conectores | C&C | Componentes en ejecución y cómo se comunican | [It1](Iteracion-1), [It3](Iteracion-3), final en [It4](Iteracion-4) |
| Despliegue | Asignación | Regiones, zonas y ubicación de los componentes | [It3](Iteracion-3) |
| Diagramas de secuencia | Comportamiento | Escenarios clave paso a paso | [It2](Iteracion-2), [It3](Iteracion-3), [It4](Iteracion-4) |

---

## 1. Vista de Módulos

### 1.1 Capas de un servicio (Service Application)

Todos los microservicios siguen la misma estructura en tres capas (ADR-012). El ejemplo es Trip Command, con el *Transactional Outbox* incorporado en la Iteración 3 (ADR-016).

```mermaid
flowchart TD
    subgraph API_LAYER [" 1. Capa de API "]
        CTRL["«controller»<br/>TripCommandController<br/>(Endpoints REST)"]
        CONS["«event consumer»<br/>ReservationEventsConsumer<br/>(Escucha Kafka)"]
    end

    subgraph BUSINESS_LAYER [" 2. Capa de Negocio "]
        SRV["«service»<br/>TripService"]
        DOM["«entities»<br/>Viaje, Reserva y subtipos"]
        PUB["«event publisher»<br/>TripEventPublisher"]
    end

    subgraph DATA_LAYER [" 3. Capa de Datos "]
        REP["«repository»<br/>TripRepository"]
        SQL[("PostgreSQL")]
    end

    REL["Outbox Relay"]
    KAFKA{{"Kafka: TripUpdated"}}

    CTRL -->|invoca| SRV
    CONS -->|invoca| SRV
    SRV -->|aplica reglas en| DOM
    SRV -->|persiste mediante| REP
    SRV -->|registra evento con| PUB
    REP -->|"tablas + outbox"| SQL
    PUB -->|"guarda evento (misma transacción)"| REP
    REL -->|lee pendientes| SQL
    REL --> KAFKA

    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef bus fill:#EEEDFE,stroke:#534AB7,color:#26215C
    class REL nuevo
    class KAFKA bus
```

### 1.2 Servicios de ingesta

Interior de Email Ingestion y Provider Integration (ADR-022, ADR-023, ADR-024). En verde se ve cómo se agrega un medio de transporte nuevo sin modificar lo existente (QA-9).

```mermaid
flowchart TD
    subgraph EML [" Email Ingestion "]
        F["Filtro de remitentes<br/>(whitelist)"]
        R["Registro de parsers"]
        P1["Parser<br/>aerolínea"]
        P2["Parser<br/>hotel"]
        P3["Parser<br/>rentadora"]
        PN["Parser<br/>nuevo medio"]
        RQ["Cola de revisión"]
        PUB1["Publicador"]
        F --> R
        R --> P1 & P2 & P3 & PN
        R -.->|no reconocido| RQ
        P1 & P2 & P3 & PN --> PUB1
    end

    subgraph PRV [" Provider Integration "]
        A1["Adaptador<br/>aerolínea"]
        A2["Adaptador<br/>hotel"]
        A3["Adaptador<br/>rentadora"]
        AN["Adaptador<br/>nuevo medio"]
        T["Traductor a<br/>modelo canónico"]
        V["Validador"]
        RJ["Registro de rechazos"]
        A1 & A2 & A3 & AN --> T
        T --> V
        V -.->|inválido| RJ
    end

    SR[("Schema Registry")]
    OUT{{"Kafka · ReservationDetected"}}

    PUB1 --> OUT
    V -->|válido| OUT
    V -.-> SR

    classDef plugin fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef err fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
    classDef bus fill:#EEEDFE,stroke:#534AB7,color:#26215C
    class P1,P2,P3,A1,A2,A3 plugin
    class PN,AN nuevo
    class RQ,RJ err
    class OUT bus
```

---

## 2. Modelo de Dominio

Entidades del negocio dentro de Trip Command (ADR-011, ampliado por ADR-023 y ADR-025).

```mermaid
classDiagram
    class Viajero {
        +UUID id
        +String nombre
        +String email
        +String idioma
        +String regionHome
        +UUID agenciaPreferidaId
    }

    class Viaje {
        +UUID id
        +UUID viajeroId
        +String nombre
        +EstadoViaje estado
        +agregarOActualizarReserva(Reserva r)
        +compartirCon(String email)
        +revocarAcceso(UUID personaId)
        +archivarSiCorresponde(Date hoy)
    }

    class Reserva {
        <<abstract>>
        +UUID id
        +String proveedor
        +String codigoConfirmacion
        +EstadoReserva estado
        +FuenteReserva fuente
        +DateTime inicio
        +DateTime fin
        +String zonaHoraria
        +esMismaReserva(Reserva otra)
    }

    class ReservaVuelo
    class ReservaAlojamiento
    class ReservaAuto
    class ReservaTren
    class ReservaBus

    class AccesoCompartido {
        +UUID personaId
        +String email
        +EstadoInvitacion estado
        +DateTime vence
    }

    class RemitenteSeguro {
        +String dominio
    }

    class EstadoReserva {
        <<enumeration>>
        CONFIRMADA
        MODIFICADA
        CANCELADA
    }

    Viajero "1" --> "*" Viaje : es titular de
    Viajero "1" --> "*" RemitenteSeguro : whitelist
    Viaje "1" *-- "*" Reserva : contiene
    Viaje "1" *-- "*" AccesoCompartido : designados
    Reserva <|-- ReservaVuelo
    Reserva <|-- ReservaAlojamiento
    Reserva <|-- ReservaAuto
    Reserva <|-- ReservaTren
    Reserva <|-- ReservaBus
    Reserva ..> EstadoReserva
```

---

## 3. Vista de Componentes y Conectores

Componentes en ejecución y su comunicación. Línea simple: síncrono · Línea gruesa: asíncrono por Kafka · En violeta: topics de Kafka · En verde: componentes agregados en la Iteración 4.

```mermaid
flowchart LR
    PIN(["Proveedores<br/>(notificaciones)"])
    PAPI(["Proveedores<br/>(APIs y casillas)"])
    AGE(["Agencia preferida"])
    RS(["Redes sociales"])

    subgraph CLIENTS [" Clientes "]
        WEB["Front-End Web"]
        MOB["Front-End Móvil (GPS)"]
    end

    subgraph PERIM [" Perímetro "]
        WR["Webhook Receiver"]
        GW["API Gateway"]
    end

    subgraph ING [" Ingesta "]
        EML["Email Ingestion"]
        PRV["Provider Integration"]
    end

    subgraph CORE [" Negocio "]
        CMD["Trip Command"]
        QRY["Trip Query"]
        AGY["Agency Integration"]
        SCH["Scheduler"]
        ANA["Analytics Ingestion"]
    end

    subgraph SECU [" Seguridad "]
        SEC[("Secret Store + KMS")]
        SR[("Schema Registry")]
        AUD[("Audit Log")]
    end

    T1{{"Kafka<br/>notificaciones"}}
    T2{{"Kafka<br/>ReservationDetected"}}
    T3{{"Kafka<br/>TripUpdated"}}

    PIN --> WR
    WR ==> T1
    T1 ==> EML & PRV
    PAPI <--> EML & PRV
    EML & PRV ==> T2
    T2 ==> CMD
    CMD ==> T3
    T3 ==> QRY & ANA

    CLIENTS --> GW
    CLIENTS -.->|link protegido| RS
    GW --> CMD & QRY & AGY
    AGY <--> AGE
    SCH --> CMD

    EML -.-> SEC
    PRV -.-> SR
    QRY -.-> AUD

    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef bus fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class AGY,SCH,AUD,SR nuevo
    class T1,T2,T3 bus
    class PIN,PAPI,AGE,RS ext
```

---

## 4. Vista de Despliegue

Distribución física en regiones y zonas de disponibilidad (ADR-018, ADR-020). Ningún componente tiene una sola copia: si cae una zona quedan dos, y si cae la región queda la secundaria.

```mermaid
flowchart TD
    USER(["Usuarios Web / Móvil"])
    PROV(["Proveedores de correo y viajes"])
    CDN["CDN<br/>contenido estático"]
    GLB["Balanceador global<br/>ruteo a región home"]

    subgraph REGA [" Región A · home "]
        direction LR
        Z1["<b>Zona 1</b><br/>Servicios (K8s)<br/>PostgreSQL primario<br/>Kafka broker 1<br/>Read DB + Redis"]
        Z2["<b>Zona 2</b><br/>Servicios (K8s)<br/>PostgreSQL réplica sync<br/>Kafka broker 2<br/>Read DB + Redis"]
        Z3["<b>Zona 3</b><br/>Servicios (K8s)<br/>Kafka broker 3<br/>Read DB + Redis"]
    end

    subgraph REGB [" Región B · secundaria "]
        direction LR
        ZB["<b>Zonas 1 a 3</b><br/>Misma topología<br/>PostgreSQL réplica async"]
    end

    USER --> CDN
    USER --> GLB
    PROV --> GLB
    GLB --> REGA
    GLB -.->|failover| REGB
    REGA -.->|replicación async| REGB

    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    classDef net fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef zone fill:#E6F1FB,stroke:#185FA5,color:#0C447C
    classDef zoneb fill:#F1EFE8,stroke:#888780,color:#444441,stroke-dasharray: 4 3
    class USER,PROV ext
    class CDN,GLB net
    class Z1,Z2,Z3 zone
    class ZB zoneb
```

---

## 5. Diagramas de Secuencia

| Escenario | Driver | Dónde está |
|---|---|---|
| Consolidación automática de una reserva | UC1, UC9, CRN-6 | [Iteración 2](Iteracion-2) |
| Cancelación de vuelo visible en menos de 5 minutos | QA-1 | [Iteración 3](Iteracion-3) |
| Caída de la zona del PostgreSQL primario | QA-4 | [Iteración 3](Iteracion-3) |
| Un no designado intenta ver un itinerario compartido | QA-7 | [Iteración 4](Iteracion-4) |
| Llega un mensaje inválido de un proveedor | QA-8 | [Iteración 4](Iteracion-4) |


