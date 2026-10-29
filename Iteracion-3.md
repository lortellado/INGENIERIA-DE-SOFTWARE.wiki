## Step 1: Review inputs

Partimos del Design Kanban de la Iteración 2. La estructura general (It1) y la funcionalidad primaria (It2) ya están resueltas, así que, siguiendo el roadmap de ADD para sistemas *greenfield*, ahora corresponde trabajar sobre los atributos de calidad que quedaron parcialmente abordados.

### Entradas de la iteración

| Driver | Estado tras It2 | Qué falta |
|---|---|---|
| **QA-1** Frescura < 5 min (H, H) | Parcial | La ingesta de correos se definió por sondeo, que no escala (ver tabla siguiente). |
| **QA-4** Disponibilidad ≤ 5 min/mes (H, H) | Parcial | Command DB, Read DB y Kafka siguen siendo puntos únicos de falla. |
| **QA-5** Escalabilidad ante picos (H, H) | Parcial | No hay autoescalado ni protección ante sobrecarga. |
| **QA-2 / QA-3** Latencia web y móvil (H, M) | Parcial | Falta sostener la latencia durante los picos (caché, CDN). |
| **QA-10** Multirregión (M, H) y **CON-4** | No abordado | Falta la topología de despliegue. |
| **CRN-3** Resiliencia ante terceros | Parcial | No hay timeouts, reintentos ni corte ante proveedores caídos. |
| **CRN-7** Observabilidad | Parcial | No hay forma de medir QA-1 y QA-4. |
| **CRN-10** Caché / **CRN-11** Reintentos y DLQ | No abordado | Surgieron en la Iteración 2. |
| **CRN-12** Publicación confiable de eventos *(nuevo)* | No abordado | Ver explicación abajo. |

**CRN-12** surge al revisar el diseño de la Iteración 2. Trip Command guarda en PostgreSQL y después publica en Kafka en dos pasos separados: si falla entre ambos, el evento se pierde. Además, `TripUpdated` solo lleva IDs, por lo que Trip Query tendría que consultar a Trip Command de forma síncrona, lo cual contradice el ADR-001.

Las restricciones que más condicionan esta iteración son **CON-4** (operación global), **CON-5** (la ingesta solo puede operar sobre casillas autorizadas) y **CON-3** (dependemos de los mecanismos que ofrezcan los proveedores de correo).

### Números que guían el diseño

| Magnitud | Cálculo | Consecuencia |
|---|---|---|
| Presupuesto de inactividad | 5 min / 43.200 min por mes ≈ **99,988 %** | Una recuperación manual de ~15 min consume tres meses de presupuesto. La recuperación tiene que ser automática. |
| Sondeo de correos | 15 M casillas / 300 s = **50.000 consultas/s** | Inviable por los límites de los proveedores y por costo. Hay que cambiar la estrategia de ingesta. |
| Pico de carga | 5× la carga normal (supuesto, el enunciado no lo fija) | La capacidad tiene que ser elástica, no fija. |

### Drivers diferidos

* **Iteración 4:** seguridad (QA-6, QA-7), interoperabilidad y extensibilidad (QA-8, QA-9), contratos formales (CRN-5), parseo de correos y adaptadores por proveedor (UC1, UC9) y funcionalidad secundaria (UC2, UC3, UC5–UC8, QA-11). QA-6 es (H, H), pero se deja para la Iteración 4 por lo explicado en el Step 2.

---

## Step 2: Iteration goal

**Goal:** Satisfacer los escenarios de frescura (QA-1), disponibilidad (QA-4) y escalabilidad (QA-5), definiendo las tácticas de tolerancia a fallas y elasticidad y la topología de despliegue que las soporta.

**Por qué este objetivo:**
* Quedan cuatro escenarios (H, H) parcialmente abordados: QA-1, QA-4, QA-5 y QA-6. El criterio de ADD es atacar primero lo de mayor prioridad y riesgo, pero entre estos cuatro elegimos los que obligan a decidir el despliegue físico, que es lo más costoso de cambiar después.
* QA-1, QA-4 y QA-5 están relacionados: los picos de carga ocurren durante disrupciones masivas, que es justo cuando el sistema no puede caerse y las actualizaciones tienen que llegar a tiempo. Diseñarlos por separado llevaría a decisiones contradictorias.
* **QA-6 queda para la Iteración 4** porque sus tácticas (permisos mínimos, cifrado de tokens, auditoría y filtrado de correos) se aplican **dentro** de servicios que ya existen y no condicionan la topología. Además, su riesgo principal ya quedó mitigado en la Iteración 1 con la bóveda de secretos aislada, de acceso exclusivo de Email Ingestion. Posponerlo no obliga a rehacer nada de lo que se decide en esta iteración.

---

## Step 3: Elementos a refinar

En la Iteración 1 se refinó el sistema completo y en la Iteración 2 el interior de los servicios. En esta iteración refinamos lo que define el comportamiento en ejecución: **dónde corre cada componente, cuántas copias tiene y cómo se comunica**.

| Elemento | Qué se refina | Drivers |
|---|---|---|
| Infraestructura de despliegue | Regiones, zonas y asignación de componentes | QA-4, QA-5, QA-10 |
| Command DB y Read DB | Replicación, failover y particionado | QA-4, QA-5 |
| Kafka | Replicación y manejo de mensajes fallidos | QA-4, CRN-11 |
| Conector Trip Command → Trip Query | Publicación del evento y su contenido | QA-1, CRN-12 |
| Email Ingestion | Cómo se detectan los correos nuevos | QA-1, QA-5 |
| Provider Integration | Comportamiento ante proveedores lentos o caídos | CRN-3 |
| Trip Query y API Gateway | Caché y control de carga | QA-2, QA-3, QA-5 |

**Tipo de refinamiento:** asignación a infraestructura (da origen a la vista de despliegue), replicación de elementos y refinamiento de conectores.

El modelo de dominio y la arquitectura en capas de la Iteración 2 **no se modifican**, porque estas tácticas actúan sobre la infraestructura y la comunicación, no sobre la lógica de negocio.

```mermaid
flowchart TD
    subgraph CLIENTS [" Clientes "]
        WEB["Front-End Web"]
        MOB["Front-End Móvil"]
    end

    subgraph PERIMETER [" Perímetro "]
        GW["API Gateway"]
        IDP["Identity Provider"]
    end

    subgraph BACKEND [" Servicios (Red Privada) "]
        EML["Email Ingestion"]
        PRV["Provider Integration"]
        CMD["Trip Command"]
        QRY["Trip Query"]
        ANA["Analytics Ingestion"]
        BUS{{"Kafka"}}
    end

    subgraph DATA [" Datos "]
        WDB[("Command DB")]
        RDB[("Read DB")]
        SEC[("Secret Store")]
        DW[("Almacén Analítico")]
    end

    WEB --> GW
    MOB --> GW
    GW -.-> IDP
    GW --> CMD
    GW --> QRY
    EML -.-> SEC
    EML ==> BUS
    PRV ==> BUS
    BUS ==> CMD
    CMD ==> BUS
    BUS ==> QRY
    BUS ==> ANA
    CMD --> WDB
    QRY --> RDB
    ANA --> DW

    classDef refinar fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#712B13
    classDef igual fill:#F1EFE8,stroke:#888780,color:#444441
    class GW,EML,PRV,CMD,QRY,BUS,WDB,RDB refinar
    class WEB,MOB,IDP,ANA,SEC,DW igual
```

> En naranja, los elementos que se refinan en esta iteración. En gris, los que no cambian.

---

## Step 4: Design concepts y alternativas descartadas

No agregamos estilos nuevos: se mantiene la arquitectura de la Iteración 1. Lo que se suma son tácticas y patrones sobre los elementos del Step 3.

| # | Decisión | Táctica / Patrón | Por qué | Drivers | ADR |
|---|---|---|---|---|---|
| D1 | Ingesta de correos por notificaciones push | *Event notification* (push de Gmail / Microsoft Graph, IMAP IDLE) | El proveedor nos avisa cuando llega un correo, en vez de consultar 15 M casillas cada 5 min. Un sondeo cada 6 h recupera notificaciones perdidas. | QA-1, QA-5 | 015 |
| D2 | Transactional Outbox | *Transactions* | El viaje y su evento se guardan en la misma transacción. Un proceso aparte los publica en Kafka, así no se pierden eventos. | QA-1, QA-4, CRN-12 | 016 |
| D3 | Eventos con el estado completo del viaje | *Event-Carried State Transfer* | Trip Query actualiza su copia sin llamar a Trip Command. | QA-1, CRN-12 | 016 |
| D4 | Consumidores idempotentes, reintentos y DLQ | *Retry*, *Exception handling* | Kafka puede entregar un mensaje dos veces: se descartan los repetidos. Los que fallan siempre van a una DLQ sin bloquear al resto. | CRN-11 | 017 |
| D5 | Timeout, circuit breaker y bulkhead por proveedor | *Timeout*, *Removal from service* | Si una aerolínea se cae, dejamos de llamarla y no afecta a las demás. | CRN-3 | 017 |
| D6 | Replicación de bases y Kafka en 3 zonas | *Active / Passive redundancy*, *Heartbeat* | PostgreSQL con réplica sincrónica y failover automático; Read DB y Kafka replicados en 3 zonas. | QA-4 | 018 |
| D7 | Degradación controlada | *Degradation* | Si falla la escritura, el usuario sigue viendo su itinerario y los eventos esperan en Kafka. | QA-4 | 018 |
| D8 | Autoescalado horizontal | *Increase resources*, *Introduce concurrency* | Lectura escala por pedidos/s; consumidores de Kafka por mensajes pendientes (lag). | QA-5 | 019 |
| D9 | Particionado por `traveler_id` | *Partitioning* | Reparte la carga de 15 M de cuentas entre nodos. | QA-5 | 019 |
| D10 | Rate limiting y descarte priorizado | *Manage event rate*, *Prioritize events* | En un pico extremo se descarta primero lo no crítico para preservar la consulta del itinerario. | QA-5 | 019 |
| D11 | Caché (Redis) y CDN | *Maintain multiple copies of data* | Sostiene los 800 ms y el FCP < 1,4 s durante los picos. | QA-2, QA-3, CRN-10 | 019 |
| D12 | Multirregión activo-activo con región "home" | *Active redundancy* | Cada usuario escribe en su región, con réplica en otra. Todas las regiones atienden tráfico. | QA-10, QA-4 | 020 |
| D13 | Monitoreo de SLOs y frescura | *Monitor* | Cada evento lleva la hora del cambio en la fuente, lo que permite medir QA-1 de punta a punta. | CRN-7 | 021 |

### Alternativas descartadas

| Alternativa | Se descarta porque |
|---|---|
| Sondear todas las casillas (vs. D1) | 50.000 consultas/s excede los límites de los proveedores; bajar la frecuencia rompe QA-1. |
| Publicar en Kafka después de guardar, o 2PC (vs. D2) | La primera pierde eventos ante fallas; Kafka no soporta 2PC de forma nativa y acoplaría la disponibilidad de la base con la del broker. |
| Backups con restauración manual (vs. D6) | Restaurar lleva horas y el presupuesto es de 5 min/mes. |
| Capacidad fija para el pico (vs. D8) | Paga recursos ociosos y falla si el pico supera lo estimado. |
| Una sola región (vs. D12) | La caída de la región viola QA-4 y los usuarios lejanos no cumplen la latencia. |
| Multirregión activo-pasivo (vs. D12) | La región pasiva queda ociosa y no mejora la latencia global. |
| Escritura en cualquier región (vs. D12) | Dos regiones podrían modificar el mismo viaje a la vez, rompiendo la consistencia que elegimos para deduplicar (ADR-013). |

### Costos asumidos

* Más componentes, réplicas y regiones: mayor costo y complejidad operativa.
* Si cae una región entera pueden perderse los últimos segundos de cambios (la réplica entre regiones es asíncrona). El sondeo de reconciliación los recupera.
* Dependemos de que los proveedores mantengan sus mecanismos de notificación.

---

## Step 5: Instanciación

| Componente | Nuevo / Modificado | Responsabilidad | Decisión |
|---|---|---|---|
| **Webhook Receiver** | Nuevo | Recibe las notificaciones push de correo y los webhooks de proveedores. Responde de inmediato y publica `MailboxChanged` o `ProviderUpdateReceived` en Kafka. Está separado de la ingesta porque los proveedores dan de baja la suscripción si respondemos lento. | D1 |
| **Outbox Relay** | Nuevo | Lee los eventos pendientes de la tabla `outbox` y los publica en Kafka. | D2 |
| **Redis** | Nuevo | Caché de itinerarios. Se invalida con cada `TripUpdated`. | D11 |
| **CDN** | Nuevo | Sirve los archivos estáticos de la web y la app. | D11 |
| **Monitoreo** (Prometheus, Grafana, OpenTelemetry) | Nuevo | Métricas, trazas y alertas de disponibilidad, lag y frescura. | D13 |
| **Email Ingestion** | Modificado | Ya no sondea: consume `MailboxChanged` y pide al proveedor solo los mensajes nuevos. Hace una reconciliación cada 6 h. | D1 |
| **Provider Integration** | Modificado | Timeout, circuit breaker y pool de conexiones propio por proveedor. | D5 |
| **Trip Command** | Modificado | Guarda viaje + evento en la misma transacción. Descarta eventos ya procesados. | D2, D4 |
| **Trip Query** | Modificado | Actualiza su proyección con el contenido del evento. Ignora versiones viejas. | D3, D4 |
| **API Gateway** | Modificado | Límite de pedidos por usuario y descarte priorizado. | D10 |

**Datos y mensajería:**
* **Command DB:** PostgreSQL primario + réplica sincrónica en otra zona (failover automático) + réplica asíncrona en la región secundaria.
* **Read DB:** particionada por `traveler_id`, con réplicas en 3 zonas.
* **Kafka:** 3 brokers en 3 zonas, factor de replicación 3, topics particionados por `traveler_id` y una DLQ por topic.

**Evento `TripUpdated`** (el contrato AsyncAPI completo se define en la Iteración 4):

```json
{
  "eventId": "uuid",
  "tripId": "uuid",
  "travelerId": "uuid",
  "version": 8,
  "sourceTimestamp": "2026-11-02T14:03:10Z",
  "trip": { "nombre": "...", "fechaInicio": "...", "fechaFin": "...", "reservas": [] }
}
```

`version` permite descartar eventos viejos o duplicados y `sourceTimestamp` permite medir la frescura real.

---

## Step 6: Sketch de vistas y registro de decisiones

### Vista de despliegue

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

> Cada zona tiene todos los servicios replicados. PostgreSQL replica de forma sincrónica de la zona 1 a la zona 2, y de forma asíncrona hacia la región B. Línea punteada: camino ante falla o replicación asíncrona.

Ningún componente queda con una sola copia: si cae una zona quedan dos, y si cae la región queda la secundaria.

### Secuencia: cancelación de vuelo visible en menos de 5 minutos (QA-1)

```mermaid
sequenceDiagram
    autonumber
    participant AER as Aerolínea
    participant WR as Webhook Receiver
    participant BUS as Kafka
    participant PRV as Provider Integration
    participant CMD as Trip Command
    participant DB as Command DB
    participant REL as Outbox Relay
    participant QRY as Trip Query

    rect rgb(230, 241, 251)
    Note over AER,PRV: Ingesta
    AER->>WR: Webhook "vuelo cancelado"
    WR-->>AER: 202 Accepted
    WR->>BUS: ProviderUpdateReceived
    BUS->>PRV: consume
    PRV->>AER: GET reserva (timeout + circuit breaker)
    AER-->>PRV: datos de la reserva
    PRV->>BUS: ReservationDetected
    end

    rect rgb(250, 238, 218)
    Note over BUS,REL: Consolidación
    BUS->>CMD: consume
    CMD->>DB: transacción: Viaje + outbox
    REL->>DB: lee pendientes
    REL->>BUS: TripUpdated (viaje completo)
    end

    rect rgb(225, 245, 238)
    Note over BUS,QRY: Proyección
    BUS->>QRY: consume
    QRY->>QRY: actualiza e invalida caché
    end
```

### Secuencia: caída de la zona del PostgreSQL primario (QA-4)

```mermaid
sequenceDiagram
    autonumber
    participant MON as Monitor
    participant PG1 as PostgreSQL primario
    participant PG2 as PostgreSQL réplica
    participant CMD as Trip Command
    participant QRY as Trip Query
    actor USR as Viajero

    MON->>PG1: heartbeat
    Note over PG1: Cae la zona 1
    MON->>MON: 3 heartbeats sin respuesta
    MON->>PG2: promover a primario
    PG2-->>MON: ok, sin pérdida de datos
    MON->>CMD: nuevo primario
    Note over CMD: Retoma los eventos acumulados en Kafka

    rect rgb(225, 245, 238)
    Note over QRY,USR: La lectura nunca se interrumpe
    USR->>QRY: GET itinerario
    QRY-->>USR: 200 OK
    end
```

### Vista C&C actualizada

```mermaid
flowchart LR
    PIN(["Proveedores<br/>(notificaciones)"])
    PAPI(["Proveedores<br/>(APIs y casillas)"])

    subgraph CLIENTS [" Clientes "]
        WEB["Front-End Web"]
        MOB["Front-End Móvil"]
    end

    subgraph PERIM [" Perímetro "]
        WR["Webhook Receiver"]
        CDN["CDN"]
        GW["API Gateway"]
    end

    subgraph ING [" Ingesta "]
        EML["Email Ingestion"]
        PRV["Provider Integration"]
    end

    subgraph WRITE [" Escritura "]
        CMD["Trip Command"]
        WDB[("Command DB<br/>+ Outbox")]
        REL["Outbox Relay"]
    end

    subgraph READ [" Lectura "]
        QRY["Trip Query"]
        CACHE[("Redis")]
        RDB[("Read DB")]
    end

    T1{{"Kafka<br/>MailboxChanged /<br/>ProviderUpdateReceived"}}
    T2{{"Kafka<br/>ReservationDetected"}}
    T3{{"Kafka<br/>TripUpdated"}}

    PIN -->|push / webhooks| WR
    WR ==> T1
    T1 ==> EML & PRV
    EML <--> PAPI
    PRV <--> PAPI
    EML & PRV ==> T2
    T2 ==> CMD
    CMD --> WDB
    REL --> WDB
    REL ==> T3
    T3 ==> QRY
    QRY --> CACHE
    QRY --> RDB

    WEB --> CDN
    WEB & MOB --> GW
    GW -->|queries| QRY
    GW -->|commands| CMD

    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef bus fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class CDN,WR,REL,CACHE nuevo
    class T1,T2,T3 bus
    class PIN,PAPI ext
```

> En verde, los componentes nuevos. En violeta, los topics de Kafka. Línea simple: síncrono · Línea gruesa: asíncrono. Identity Provider, Secret Store y Analytics no cambian y se omiten.

### ADRs de la iteración

| ADR | Título | Decisiones |
|---|---|---|
| [ADR-015](ADRs-IT3#adr-015) | Ingesta de correos por notificaciones push | D1 |
| [ADR-016](ADRs-IT3#adr-016) | Transactional Outbox y eventos autocontenidos | D2, D3 |
| [ADR-017](ADRs-IT3#adr-017) | Resiliencia de mensajería y ante proveedores | D4, D5 |
| [ADR-018](ADRs-IT3#adr-018) | Replicación, failover y degradación controlada | D6, D7 |
| [ADR-019](ADRs-IT3#adr-019) | Autoescalado, particionado, control de carga y caché | D8–D11 |
| [ADR-020](ADRs-IT3#adr-020) | Multirregión activo-activo con región home | D12 |
| [ADR-021](ADRs-IT3#adr-021) | Monitoreo de SLOs y frescura | D13 |

---

## Step 7: Análisis y Design Kanban

**¿Se cumplió el objetivo?** Sí, a nivel de diseño: no quedan puntos únicos de falla, la capacidad es elástica, la ingesta ya no depende del sondeo y existe la vista de despliegue. Los tiempos siguientes son estimaciones que se validarán con el prototipo.

| QA-1: tramo | Normal | Pico |
|---|---|---|
| Aviso del proveedor | segundos | < 1 min |
| Ingesta hasta `ReservationDetected` | < 10 s | < 1 min |
| Consolidación + Outbox Relay | < 2 s | < 30 s |
| Proyección en Trip Query | < 2 s | < 30 s |
| **Total** | **< 1 min** | **< 3 min** (con margen para reintentos) |

| QA-4: falla | Recuperación | Impacto |
|---|---|---|
| Instancia de un servicio | Se reemplaza en segundos | Ninguno |
| Zona del PostgreSQL primario | Failover automático en ~30 s | La lectura sigue; las escrituras se demoran |
| Broker de Kafka | Nuevo líder en segundos | Ninguno |
| Región completa | Failover global en ~1–2 min | Es el único caso que consume presupuesto; es poco frecuente |

### Design Kanban

| Not Yet Addressed | Partially Addressed | Completely Addressed |
|---|---|---|
| **UC2** (Filtrar remitentes)<br>**UC5** (Archivar viajes)<br>**UC6** (Agencia preferida)<br>**UC7** (Compartir itinerario)<br>**UC8** (Analítica)<br>**QA-7** (Seguridad itinerarios)<br>**QA-9** (Nuevos transportes)<br>**QA-11** (GPS)<br>**CRN-13** (Renovación de suscripciones)<br>**CRN-14** (Costo de infraestructura)<br>*Módulo avanzado* | **UC1** (falta parseo de correos)<br>**UC3** (falta resto de la gestión manual)<br>**UC4** (falta endpoint del panel)<br>**UC9** (faltan adaptadores)<br>**QA-6** (Seguridad correos)<br>**QA-8** (Interoperabilidad)<br>**QA-10** (falta idioma y formatos)<br>**CRN-2** (falta anonimización)<br>**CRN-4** (Custodia de datos)<br>**CRN-5** (falta especificación formal)<br>**CON-3** (Correo y redes) | **CRN-1**, **CRN-6**<br>**CON-1**, **CON-2**, **CON-4**, **CON-5**<br>**QA-1** (push + outbox)<br>**QA-2** / **QA-3** (caché + CDN)<br>**QA-4** (redundancia multi-zona y multirregión)<br>**QA-5** (autoescalado + particionado)<br>**CRN-3** (circuit breaker + bulkhead)<br>**CRN-7** (monitoreo de SLOs)<br>**CRN-10** (caché)<br>**CRN-11** (reintentos + DLQ)<br>**CRN-12** (outbox + eventos completos) |

### Nuevas concerns

* **CRN-13 (Renovación de suscripciones push):** las suscripciones de correo vencen (en Gmail, cada 7 días) y hay que renovarlas para 15 M de cuentas, o darlas de baja si el usuario revoca el permiso.
* **CRN-14 (Costo de infraestructura):** tres zonas por región y dos regiones aumentan el costo. Habrá que definir cómo reducir capacidad fuera de los picos.

### Próxima iteración

**Iteración 4:** seguridad (QA-6, QA-7), interoperabilidad (QA-8) y evolucionabilidad (QA-9), refinando el interior de los servicios de ingesta, especificando los contratos formales (CRN-5) y completando la funcionalidad secundaria.