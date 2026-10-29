# Iteración 4

## Step 1: Review inputs

Partimos del Design Kanban de la Iteración 3. La estructura, la funcionalidad primaria y los atributos de runtime ya están resueltos. Esta es la última iteración de la primera entrega, así que tomamos todo lo que quedó pendiente: los atributos de calidad (H, M) restantes y la funcionalidad secundaria.

### Entradas de la iteración

| Driver | Estado tras It3 | Qué falta |
|---|---|---|
| **QA-6** Seguridad en correos (H, H) | Parcial | Hay bóveda de secretos, pero faltan permisos mínimos, rotación, auditoría y notificación de accesos indebidos. |
| **QA-7** Itinerarios compartidos (H, M) | No abordado | No existe el mecanismo para compartir ni el control de acceso por viaje. |
| **QA-8** Interoperabilidad (H, M) | Parcial | Solo hay un wrapper macro; falta el adaptador por proveedor y la validación de mensajes. |
| **QA-9** Nuevos medios de transporte (H, M) | No abordado | El modelo de reservas usa `tipoTransporte: String` y no tiene autos, trenes ni buses. |
| **QA-10** Multirregión (M, H) | Parcial | Falta idioma, formatos y zonas horarias. |
| **QA-11** GPS (M, L) | No abordado | Falta definir cómo la app usa la ubicación. |
| **CRN-2** / **CRN-4** Analítica y datos personales | Parcial | Los datos llegan al almacén analítico sin anonimizar. |
| **CRN-5** Contratos formales | Parcial | Las interfaces están identificadas pero no especificadas (y el ADR-014 las planteaba *code-first*). |
| **CRN-13** Renovación de suscripciones | No abordado | Surgió en la Iteración 3. |
| **CRN-14** Costo de infraestructura | No abordado | Surgió en la Iteración 3. |
| **UC1** y **UC9** | Parcial | Falta el interior de la ingesta: parseo de correos y adaptadores. |
| **UC2**, **UC3**, **UC4**, **UC5**, **UC6**, **UC7**, **UC8** y **CON-3** | No abordado / Parcial | Funcionalidad secundaria y compartir en redes sociales. |

### Medidas que guían el diseño

| Escenario | Medida de respuesta | Consecuencia |
|---|---|---|
| QA-6 | 100 % de accesos no autorizados rechazados, registrados y notificados; 0 correos expuestos | No alcanza con cifrar: hay que detectar, registrar y avisar. Y lo más seguro es no leer correos que no son de viajes. |
| QA-7 | 100 % de personas no designadas rechazadas | Un link "público" no sirve: el acceso tiene que verificarse por persona. |
| QA-8 | 100 % de mensajes válidos procesados y 100 % de inválidos rechazados y registrados | Cada mensaje tiene que validarse contra un esquema antes de entrar al sistema. |
| QA-9 | Agregar un medio sin modificar los existentes | El código de cada proveedor y de cada tipo de reserva tiene que poder agregarse por separado. |

### Drivers diferidos

* **Segunda entrega:** módulo avanzado (Sistema de Recomendación o Asistente Virtual), en una iteración propia.

---

## Step 2: Iteration goal

**Goal:** Satisfacer los escenarios de seguridad (QA-6, QA-7), interoperabilidad (QA-8) y evolucionabilidad (QA-9), refinando el interior de los servicios de ingesta, especificando los contratos formales y completando la funcionalidad secundaria.

**Por qué este objetivo:**
* QA-6 es el único (H, H) que sigue parcial, y QA-7, QA-8 y QA-9 son los (H, M) que quedan.
* A diferencia de la Iteración 3, estas tácticas se resuelven **dentro** de servicios que ya existen, sin cambiar la topología. Por eso podían esperar.
* La funcionalidad secundaria está atada a estos atributos: compartir (UC7) es QA-7, las whitelists (UC2) son QA-6 y los adaptadores (UC9) son QA-8. Conviene diseñarlos juntos.
* Los contratos (CRN-5) tienen que estar cerrados antes de implementar el prototipo con enfoque *spec-driven*.

---

## Step 3: Elementos a refinar

En esta iteración volvemos a refinar el **interior de los servicios**, como en la Iteración 2, pero ahora los de ingesta y los que manejan datos sensibles. También agregamos los componentes que faltaban para la funcionalidad secundaria.

| Elemento | Qué se refina | Drivers |
|---|---|---|
| Provider Integration | Adaptador por proveedor, modelo canónico y validación | QA-8, QA-9, UC9 |
| Email Ingestion | Filtro de remitentes y parsers de correo | QA-6, QA-9, UC1, UC2 |
| Modelo de dominio (Trip Command) | Tipos de reserva extensibles, acceso compartido, archivado | QA-9, QA-7, UC3, UC5 |
| Trip Query | Autorización por viaje y endpoint del panel | QA-7, UC4 |
| Secret Store y Webhook Receiver | Cifrado, rotación, auditoría y verificación de origen | QA-6, CRN-4 |
| Analytics Ingestion | Anonimización de datos | CRN-2, UC8 |
| *Nuevos:* Agency Integration y Scheduler | Integración con agencia y tareas programadas | UC6, UC5, CRN-13 |

**Tipo de refinamiento:** descomposición interna de servicios existentes y agregado de nuevos componentes. La topología de despliegue de la Iteración 3 **no se modifica**: los nuevos componentes se despliegan igual que el resto (replicados en las 3 zonas).

```mermaid
flowchart LR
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
        ANA["Analytics Ingestion"]
        AGY["Agency Integration"]
        SCH["Scheduler"]
    end

    subgraph DATA [" Datos "]
        SEC[("Secret Store")]
        WDB[("Command DB")]
        RDB[("Read DB")]
        DW[("Almacén Analítico")]
    end

    BUS{{"Kafka"}}

    WR ==> BUS
    BUS ==> EML & PRV
    EML -.-> SEC
    EML & PRV ==> BUS
    BUS ==> CMD & QRY & ANA
    GW --> CMD & QRY & AGY
    SCH --> CMD
    SCH --> EML
    CMD --> WDB
    QRY --> RDB
    ANA --> DW

    classDef refinar fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#712B13
    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef igual fill:#F1EFE8,stroke:#888780,color:#444441
    class WR,EML,PRV,CMD,QRY,ANA,SEC refinar
    class AGY,SCH nuevo
    class GW,BUS,WDB,RDB,DW igual
```

> En naranja, los elementos que se refinan. En verde, los componentes nuevos. En gris, los que no cambian.

---

## Step 4: Design concepts y alternativas descartadas

Igual que en la Iteración 3, no agregamos estilos nuevos. Las decisiones son tácticas y patrones sobre los elementos del Step 3.

| # | Decisión | Táctica / Patrón | Por qué | Drivers | ADR |
|---|---|---|---|---|---|
| D1 | Adaptador por proveedor con modelo canónico | *Tailor interface*, patrón *Anti-Corruption Layer* | Cada proveedor habla su formato; el adaptador lo traduce a un modelo común y el resto del sistema nunca ve las diferencias. | QA-8, UC9 | 022 |
| D2 | Validación de mensajes contra esquema | *Tailor interface* + Schema Registry | Todo mensaje se valida antes de publicarse. Los inválidos se rechazan y se registran (medida de QA-8). | QA-8 | 022 |
| D3 | Parsers de correo como plugins | *Defer binding*, patrón *Strategy* | Cada formato de correo (aerolínea, hotel, rentadora) es un parser independiente que se registra solo. Agregar uno no toca los demás. | QA-9, UC1 | 023 |
| D4 | Modelo de reserva extensible | *Abstract common services* | `Reserva` define lo común (proveedor, código, estado, fechas) y cada medio es un subtipo propio: vuelo, alojamiento, auto, tren, bus. Un medio nuevo es un subtipo + un adaptador + un parser. | QA-9 | 023 |
| D5 | Filtro de remitentes antes de leer | *Limit exposure* | Solo se descargan correos de remitentes de viaje conocidos o de la whitelist del usuario. El resto nunca se lee. | QA-6, UC2 | 024 |
| D6 | Permisos mínimos y cifrado con KMS | *Limit access*, *Encrypt data*, *Revoke access* | OAuth solo de lectura. Cada token se cifra con su propia clave, protegida por un servicio de claves (KMS). Las claves se rotan y el usuario puede revocar el acceso en cualquier momento. | QA-6, CRN-4, CON-5 | 024 |
| D7 | Auditoría, detección y aviso | *Maintain audit trail*, *Detect intrusion*, *Inform actors* | Cada acceso a un token queda registrado en un log inmutable. Los accesos anómalos se bloquean y se notifica al titular. El Webhook Receiver verifica la firma de cada notificación. | QA-6 | 024 |
| D8 | Lista de designados por viaje | *Authorize actors*, *Limit access* | El dueño invita personas por email; cada invitación es un token firmado, de un solo uso y con vencimiento. Trip Query verifica en cada pedido que quien consulta esté en la lista. | QA-7, UC7 | 025 |
| D9 | Compartir en redes con link protegido | *Authenticate actors* | Lo que se publica es un resumen sin datos sensibles y un link. Al abrirlo, se pide iniciar sesión y se verifica que la persona esté designada. | QA-7, CON-3 | 025 |
| D10 | Contratos *spec-first* | Contratos OpenAPI 3.1 y AsyncAPI 3 + *contract testing* | Primero se escriben los contratos y después el código, que se valida contra ellos en cada build. Reemplaza al ADR-014. | CRN-5, QA-8 | 026 |
| D11 | API del panel y gestión manual | *Encapsulate* | `GET /v1/viajeros/me/viajes` devuelve el panel ya armado (UC4). Las altas, cambios y bajas manuales (UC3) pasan por el agregado `Viaje`, que aplica las mismas reglas de deduplicación. | UC3, UC4 | 026 |
| D12 | Servicio de integración con agencia | *Tailor interface* | Abre un caso en la agencia preferida con el contexto del viaje y recibe sus respuestas como eventos. | UC6 | 027 |
| D13 | Scheduler de tareas | *Schedule resources* | Archiva viajes terminados según la fecha de fin en su zona horaria (UC5) y renueva las suscripciones push antes de que venzan (CRN-13). | UC5, CRN-13 | 027 |
| D14 | Anonimización antes del almacén analítico | *Limit exposure* | Analytics Ingestion reemplaza los datos personales por identificadores seudónimos. El equipo de datos analiza tendencias sin ver quién viaja. | CRN-2, UC8 | 028 |
| D15 | Internacionalización y GPS en el cliente | *Localize*, uso de APIs nativas | Fechas en UTC con la zona horaria de cada tramo; idioma y formatos se resuelven en el cliente. La app pide permiso de ubicación y calcula rutas a los puntos del itinerario. | QA-10, QA-11 | 029 |
| D16 | Escalado programado | *Schedule resources* | Se agrega capacidad antes de los picos conocidos (domingo-lunes y jueves-viernes) y se reduce fuera de ellos. | CRN-14 | 030 |

### Alternativas descartadas

| Alternativa | Se descarta porque |
|---|---|
| Que cada servicio interprete el formato de cada proveedor (vs. D1) | El formato de terceros se propaga por todo el sistema; un cambio de proveedor obliga a tocar varios servicios. |
| Un único parser de correos con reglas para todos (vs. D3) | Cada formato nuevo modifica el mismo módulo y puede romper los existentes, contradiciendo QA-9. |
| Reserva genérica con atributos clave-valor (vs. D4) | Se pierde la validación de cada tipo y las reglas de negocio quedan dispersas. |
| Leer toda la casilla y filtrar después (vs. D5) | Expone correos personales que no tienen relación con viajes. |
| Una sola clave para cifrar todos los tokens (vs. D6) | Si esa clave se filtra, quedan expuestas todas las casillas. |
| Link público "cualquiera con el link" (vs. D8) | Cualquiera que reciba el link reenviado puede ver el viaje: viola QA-7. |
| Contratos generados desde el código (vs. D10) | Es *code-first*: el contrato depende de la implementación y no permite trabajar en paralelo ni validar contra la especificación. |
| Enviar los datos tal cual al almacén analítico (vs. D14) | El equipo de datos tendría acceso a información personal que no necesita. |

### Costos asumidos

* Más piezas que mantener: un adaptador y un parser por proveedor.
* *Spec-first* exige disciplina: cualquier cambio de interfaz empieza por el contrato.
* Las invitaciones agregan un paso para quien recibe un itinerario compartido.
* La anonimización limita algunos análisis individuales.

---

## Step 5: Instanciación

| Componente | Nuevo / Modificado | Responsabilidad | Decisión |
|---|---|---|---|
| **Provider Integration** | Modificado | Se divide en: un adaptador por proveedor, un traductor al modelo canónico y un validador contra el Schema Registry. Los mensajes inválidos van a un registro de rechazos. | D1, D2 |
| **Email Ingestion** | Modificado | Se divide en: filtro de remitentes, registro de parsers y un parser por formato. Los correos que ningún parser reconoce van a una cola de revisión. | D3, D5 |
| **Trip Command** | Modificado | Nuevos subtipos de reserva, lista de designados por viaje, archivado y gestión manual. | D4, D8, D11, D13 |
| **Trip Query** | Modificado | Verifica permisos por viaje en cada consulta y expone el endpoint del panel. | D8, D11 |
| **Secret Store + KMS** | Modificado | Cifrado por token con clave propia, rotación y log de accesos. | D6, D7 |
| **Webhook Receiver** | Modificado | Verifica la firma de cada notificación antes de aceptarla. | D7 |
| **Analytics Ingestion** | Modificado | Seudonimiza los datos personales antes de cargarlos. | D14 |
| **Schema Registry** | Nuevo | Guarda los esquemas de todos los eventos y valida los mensajes. | D2, D10 |
| **Agency Integration** | Nuevo | Adaptador hacia la agencia preferida: crea casos y recibe respuestas. | D12 |
| **Scheduler** | Nuevo | Tareas programadas: archivado diario y renovación de suscripciones. | D13 |
| **Audit Log** | Nuevo | Registro inmutable de accesos a datos sensibles. | D7 |

**Contratos (D10):** viven en el repositorio, en la carpeta `/specs`.
* `openapi.yaml`: endpoints del panel, gestión manual, compartir e integración con agencia.
* `asyncapi.yaml`: `MailboxChanged`, `ProviderUpdateReceived`, `ReservationDetected`, `TripUpdated`, `TripShared` y `AgencyCaseUpdated`.

**Endpoints principales:**

| Endpoint | Caso de uso |
|---|---|
| `GET /v1/viajeros/me/viajes` | UC4: panel de viajes activos |
| `GET /v1/viajes/{id}` | UC4 / UC7: detalle (dueño o designado) |
| `POST / PUT / DELETE /v1/viajes/{id}/reservas` | UC3: gestión manual |
| `POST /v1/viajes/{id}/compartidos` · `DELETE …/{personaId}` | UC7: invitar o quitar designados |
| `GET / PUT /v1/viajeros/me/whitelist` | UC2: remitentes seguros |
| `POST /v1/viajes/{id}/casos-agencia` | UC6: abrir caso con la agencia |

---

## Step 6: Sketch de vistas y registro de decisiones

### Vista de módulos: servicios de ingesta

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

> En azul, parsers y adaptadores existentes. En verde, cómo se agrega un medio nuevo (QA-9): un parser y un adaptador más, sin tocar los demás. En rojo, a dónde van los mensajes que no se pueden procesar (QA-8).

### Modelo de dominio actualizado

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

> Cambios respecto de la Iteración 2: se agregan auto, tren y bus como subtipos (QA-9), se define `EstadoReserva`, la deduplicación usa `proveedor + codigoConfirmacion` (sirve también para hoteles) y el viaje maneja su lista de designados (QA-7).

### Secuencia: un no designado intenta ver un itinerario compartido (QA-7)

```mermaid
sequenceDiagram
    autonumber
    actor DUE as Dueño
    actor INV as Invitado
    actor OTR as Otra persona
    participant GW as API Gateway
    participant CMD as Trip Command
    participant QRY as Trip Query
    participant AUD as Audit Log

    rect rgb(225, 245, 238)
    Note over DUE,CMD: Compartir
    DUE->>GW: POST /viajes/{id}/compartidos (email)
    GW->>CMD: compartirCon(email)
    CMD-->>INV: invitación (token firmado, un solo uso)
    INV->>GW: acepta invitación (con sesión iniciada)
    GW->>CMD: registra al invitado como designado
    end

    rect rgb(230, 241, 251)
    Note over INV,QRY: Acceso permitido
    INV->>GW: GET /viajes/{id}
    GW->>QRY: consulta (usuario autenticado)
    QRY->>QRY: ¿está en la lista de designados? Sí
    QRY-->>INV: 200 itinerario
    end

    rect rgb(252, 235, 235)
    Note over OTR,AUD: Acceso denegado
    OTR->>GW: GET /viajes/{id} (link reenviado)
    GW->>QRY: consulta (usuario autenticado)
    QRY->>QRY: ¿está en la lista? No
    QRY->>AUD: registra el intento
    QRY-->>OTR: 404 (no revela que el viaje existe)
    end
```

### Secuencia: llega un mensaje inválido de un proveedor (QA-8)

```mermaid
sequenceDiagram
    autonumber
    participant BUS as Kafka
    participant AD as Adaptador hotel
    participant TR as Traductor canónico
    participant VAL as Validador
    participant SR as Schema Registry
    participant RJ as Registro de rechazos

    BUS->>AD: ProviderUpdateReceived
    AD->>AD: obtiene la reserva del hotel
    AD->>TR: datos en formato del proveedor
    TR->>VAL: reserva en modelo canónico
    VAL->>SR: esquema de ReservationDetected

    alt mensaje válido
        VAL->>BUS: ReservationDetected
    else mensaje inválido (falta fecha de check-out)
        VAL->>RJ: guarda mensaje y motivo
        Note over RJ: Alerta si los rechazos de un proveedor superan el umbral
    end
```

### Vista C&C final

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

> En verde, los componentes nuevos de esta iteración. En violeta, los topics de Kafka. Para simplificar, se omiten las bases de datos, CDN, Redis y Outbox Relay, que no cambian respecto de la Iteración 3. La vista de despliegue tampoco cambia.

### ADRs de la iteración

| ADR | Título | Decisiones |
|---|---|---|
| [ADR-022](ADRs-IT4#adr-022) | Anti-Corruption Layer y validación de mensajes | D1, D2 |
| [ADR-023](ADRs-IT4#adr-023) | Extensibilidad: parsers como plugins y modelo de reserva | D3, D4 |
| [ADR-024](ADRs-IT4#adr-024) | Seguridad de correos: filtro, cifrado y auditoría | D5, D6, D7 |
| [ADR-025](ADRs-IT4#adr-025) | Compartir itinerarios con designados | D8, D9 |
| [ADR-026](ADRs-IT4#adr-026) | Contratos *spec-first* (reemplaza ADR-014) | D10, D11 |
| [ADR-027](ADRs-IT4#adr-027) | Integración con agencia y tareas programadas | D12, D13 |
| [ADR-028](ADRs-IT4#adr-028) | Anonimización de datos analíticos | D14 |
| [ADR-029](ADRs-IT4#adr-029) | Internacionalización y GPS | D15 |
| [ADR-030](ADRs-IT4#adr-030) | Escalado programado | D16 |

---

## Step 7: Análisis y Design Kanban

**¿Se cumplió el objetivo?** Sí. Todos los escenarios del Utility Tree quedan abordados y toda la funcionalidad del enunciado tiene un componente responsable. Con los contratos cerrados, el diseño está listo para implementar el prototipo.

| Escenario | Cómo se cumple la medida |
|---|---|
| QA-6: 100 % rechazados, registrados y notificados | Permisos mínimos + cifrado por token (D6), log y aviso al titular (D7). Los correos que no son de viaje nunca se leen (D5). |
| QA-7: 100 % de no designados rechazados | Verificación por persona en cada consulta (D8), sin links públicos (D9). |
| QA-8: 100 % válidos procesados / inválidos rechazados y registrados | Validación contra esquema en un único punto (D2) y registro de rechazos. |
| QA-9: nuevo medio sin modificar lo existente | Un subtipo + un adaptador + un parser nuevos (D3, D4), como muestra la vista de módulos. |

### Design Kanban

| Not Yet Addressed | Partially Addressed | Completely Addressed |
|---|---|---|
| *Módulo avanzado (segunda entrega)* | **CRN-15** (Correos no reconocidos) | **UC1** a **UC9**<br>**QA-1** a **QA-11**<br>**CON-1** a **CON-5**<br>**CRN-1** a **CRN-7**, **CRN-10** a **CRN-14** |

### Nuevas concerns

* **CRN-15 (Correos no reconocidos):** los correos de formatos sin parser quedan en la cola de revisión. Habrá que definir quién los procesa y cómo se convierten en un parser nuevo.

### Próximos pasos

* **Prototipo:** implementar el camino vertical (ingesta de una reserva → consolidación → panel) a partir de `openapi.yaml` y `asyncapi.yaml`, para demostrar la viabilidad de la arquitectura.
* **Segunda entrega:** nueva iteración ADD para el módulo avanzado elegido.