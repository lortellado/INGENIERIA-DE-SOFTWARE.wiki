# Iteración 3

## Step 1: Review inputs

### 1. Contexto de la Iteración

* **Punto de partida:** El estado del *Design Kanban* resultante de la Iteración 2. La estructura general del sistema (Iteración 1) y las estructuras internas que soportan la funcionalidad primaria (Iteración 2) ya se encuentran definidas.
* **Fundamento metodológico:** Siguiendo el roadmap de Cervantes & Kazman para sistemas *greenfield* en dominio maduro, una vez establecida la estructura general y soportada la funcionalidad primaria, las iteraciones siguientes se dedican a **satisfacer los escenarios de atributos de calidad** que quedaron parcialmente abordados, comenzando por los de mayor prioridad (H, H) del Utility Tree.
* **Design Purpose (sin cambios):** Diseñar la arquitectura del sistema *greenfield* "Trotamundos" y sentar las bases para un prototipo ejecutable bajo el enfoque *Spec-driven*. En esta iteración el foco es que la arquitectura no solo **permita**, sino que **garantice** las medidas de respuesta numéricas de los escenarios de runtime.

---

### 2. Tabla Resumen de Entradas al Backlog

| Categoría | Contenido / Alcance |
|---|---|
| **Design Purpose** | Garantizar las medidas de respuesta de los atributos de calidad de runtime y definir la topología de despliegue que los soporta. |
| **Primary Functionality** | No se incorporan casos de uso nuevos. **UC1**, **UC4** y **UC9** se toman como **caminos críticos** sobre los que se verifican los escenarios: la ingesta (UC1, UC9) para QA-1 y la lectura del panel (UC4) para QA-2, QA-3 y QA-4. |
| **QA Scenarios (Primary Drivers)** | **QA-1** Frescura < 5 min (H, H)<br>**QA-4** Disponibilidad ≤ 5 min/mes (H, H)<br>**QA-5** Escalabilidad ante picos (H, H) |
| **QA Scenarios (Secondary Drivers)** | **QA-2** Latencia web ≤ 800 ms (H, M)<br>**QA-3** Latencia móvil < 1,4 s (H, M)<br>**QA-10** Operación multirregión (M, H) — *alcance parcial* |
| **Constraints** | **CON-4** (Operación global multirregión), **CON-5** (Autorización explícita OAuth), **CON-2** y **CON-3** (APIs estándar e interoperabilidad con proveedores de correo), **CON-1** (Acceso web y móvil) |
| **Concerns** | **CRN-3** (Resiliencia ante terceros), **CRN-7** (Observabilidad), **CRN-10** (Caché), **CRN-11** (Reintentos y DLQ), **CRN-12** (Publicación confiable y autocontenida de eventos — *nuevo*) |

---

### 3. Detalle y Justificación de las Entradas

#### Atributos de Calidad Primarios

| Driver | Estado tras la Iteración 2 | Qué falta para satisfacerlo | Por qué entra en esta iteración |
|---|---|---|---|
| **QA-1** Frescura < 5 min | Parcial: comunicación asíncrona por bus de eventos | La ingesta de correos se definió por **sondeo periódico**, inviable a esta escala (ver sección 4). No existe forma de medir el tiempo de punta a punta. | Es (H, H) y el núcleo de la propuesta de valor ("único punto de verdad"): un itinerario desactualizado vuelve inútil al producto. |
| **QA-4** Disponibilidad ≤ 5 min/mes | Parcial: aislamiento de fallas entre servicios y redundancia activa en Trip Query | La **Command DB**, la **Read DB** y **Kafka** siguen siendo puntos únicos de falla. No hay failover automático ni despliegue físico definido. | Es (H, H) y el escenario de mayor riesgo técnico: el presupuesto de inactividad no admite recuperaciones manuales (ver sección 4). |
| **QA-5** Escalabilidad ante picos | Parcial: particionado por `traveler_id` y buffer en Kafka | No hay autoescalado, dimensionamiento ni protección ante sobrecarga. | Es (H, H) y los picos coinciden con las disrupciones climáticas, que es cuando más se necesita el sistema. |

#### Atributos de Calidad Secundarios

| Driver | Estado tras la Iteración 2 | Por qué se incluye |
|---|---|---|
| **QA-2 / QA-3** Latencia | Parcial: modelo de lectura documental sin *JOINs* | El escenario QA-5 exige mantener ≤ 800 ms **durante el pico**. Las tácticas de escalabilidad (réplicas, caché, CDN) impactan directamente la latencia, por lo que se diseñan en conjunto. |
| **QA-10** Multirregión | No abordado | Se incluye con **alcance parcial**: la topología de despliegue que se define para la disponibilidad (zonas y regiones) es la misma que soporta la operación multirregión. Diseñarla por separado implicaría retrabajo. La internacionalización de idioma y formatos queda fuera de esta iteración. |

#### Restricciones

* **CON-4 (Operación global multirregión):** Hasta ahora no había condicionado ninguna decisión. En esta iteración pasa a restringir directamente la topología de despliegue.
* **CON-5 (Autorización explícita OAuth):** Cualquier cambio en la estrategia de ingesta de correos debe operar solo sobre casillas con consentimiento vigente y permitir su revocación.
* **CON-2 / CON-3 (APIs estándar e interoperabilidad):** La estrategia de ingesta depende de los mecanismos que **ofrecen** los proveedores de correo y de viajes (notificaciones, webhooks, APIs). El sistema no puede imponerles un protocolo propio.
* **CON-1 (Acceso web y móvil):** Las decisiones de distribución de contenido deben servir a ambos clientes.

#### Preocupaciones Arquitectónicas (Concerns)

* **CRN-3 (Resiliencia ante terceros) — Parcial:** El bus de eventos absorbe la lentitud de los proveedores, pero no se definieron tiempos de espera, reintentos ni corte de llamadas ante un proveedor caído.
* **CRN-7 (Observabilidad) — Parcial:** Identificado en la Iteración 1. Sin monitoreo no es posible verificar empíricamente QA-1 ni QA-4.
* **CRN-10 (Caché) — No abordado:** Generado en la Iteración 2 para sostener los 800 ms bajo picos.
* **CRN-11 (Reintentos y DLQ) — No abordado:** Generado en la Iteración 2 ante caídas transitorias de la base de escritura.
* **CRN-12 (Publicación confiable y autocontenida de eventos) — Nuevo:** Detectado al analizar el diseño de la Iteración 2:
  1. El Trip Command Service persiste en PostgreSQL y **luego** publica en Kafka, en dos operaciones separadas (*dual write*). Si el servicio falla entre ambas, el evento se pierde y el panel queda desactualizado de forma indefinida, afectando QA-1 y QA-4.
  2. El evento `TripUpdated` solo transporta identificadores (`viajeId`, `travelerId`). Esto obliga al Trip Query Service a consultar sincrónicamente al Command Service para armar el itinerario, reintroduciendo el acoplamiento que el ADR-001 buscaba eliminar.

---

### 4. Análisis Cuantitativo de los Drivers (Supuestos de Diseño)

Para que las decisiones de esta iteración se justifiquen con datos y no solo con criterio, se traducen los escenarios a magnitudes concretas:

| Magnitud | Cálculo | Implicancia para el diseño |
|---|---|---|
| **Presupuesto de inactividad (QA-4)** | 30 días × 24 h × 60 min = 43.200 min/mes<br>5 / 43.200 ≈ 0,0116 % → **99,988 %** | Una sola recuperación manual de ~15 min consume el presupuesto de tres meses. La detección y la recuperación de fallas deben ser **automáticas y en segundos**. |
| **Ingesta por sondeo (QA-1, QA-5)** | 15.000.000 casillas / 300 s = **50.000 consultas/s**<br>(solo las 2 M activas: ≈ 6.700 consultas/s) | Inviable por los límites de uso que imponen los proveedores de correo y por costo. Además, la gran mayoría de las consultas devolvería "sin correos nuevos". Es necesario **cambiar la estrategia de ingesta**. |
| **Presupuesto de frescura (QA-1)** | 5 min de punta a punta | El tiempo debe repartirse entre detección, ingesta, consolidación y proyección, y los reintentos ante fallas transitorias también deben entrar en esa cota. |
| **Pico de carga (QA-5)** | 5× la carga normal (supuesto: el enunciado no fija el valor) | Una capacidad fija dimensionada para el pico es costosa e insuficiente si el pico es mayor. Se requiere **capacidad elástica**. |

---

### 5. Drivers Diferidos (Alcance Fuera de esta Iteración)

* **Diferidos a la Iteración 4** (no condicionan la topología de runtime; se resuelven con tácticas internas a servicios ya ubicados):
  * Seguridad de correos e itinerarios compartidos (**QA-6**, **QA-7**, **CRN-4**).
  * Interoperabilidad detallada y extensibilidad (**QA-8**, **QA-9**), incluyendo el parseo interno de correos (**UC1**) y los adaptadores por proveedor (**UC9**).
  * Especificación formal de contratos OpenAPI / AsyncAPI (**CRN-5**).
  * Funcionalidad secundaria: **UC2**, **UC3**, **UC5**, **UC6**, **UC7**, **UC8**, y la anonimización analítica (**CRN-2**).
  * Usabilidad GPS (**QA-11**) e internacionalización de idioma y formatos (resto de **QA-10**).
* **Diferido a la Iteración 5 (Segunda Entrega):**
  * Requerimiento funcional avanzado (Sistema de Recomendación o Asistente Virtual).

---

### 6. Estado del Design Backlog al Iniciar la Iteración

| Elemento | Columna actual | Origen |
|---|---|---|
| **QA-1** Frescura < 5 min | Partially Addressed | Utility Tree (H, H) |
| **QA-4** Disponibilidad ≤ 5 min/mes | Partially Addressed | Utility Tree (H, H) |
| **QA-5** Escalabilidad ante picos | Partially Addressed | Utility Tree (H, H) |
| **QA-2 / QA-3** Latencia web y móvil | Partially Addressed | Utility Tree (H, M) |
| **QA-10** Multirregión | Not Yet Addressed | Utility Tree (M, H) |
| **CON-4** Operación global multirregión | Not Yet Addressed | Restricciones |
| **CRN-3** Resiliencia ante terceros | Partially Addressed | Análisis inicial |
| **CRN-7** Observabilidad | Partially Addressed | Iteración 1 |
| **CRN-10** Caché | Not Yet Addressed | Iteración 2 |
| **CRN-11** Reintentos y DLQ | Not Yet Addressed | Iteración 2 |
| **CRN-12** Publicación confiable de eventos | Not Yet Addressed | Análisis de la Iteración 2 (nuevo) |

## Paso 2 — Objetivo de la iteración

### 1. Definición del Goal

* **Iteration Goal:** **Satisfacer los escenarios de frescura (QA-1), disponibilidad (QA-4) y escalabilidad (QA-5), diseñando las tácticas de tolerancia a fallas, elasticidad e ingesta en tiempo cercano al real, y la topología de despliegue que las soporta.**

---

### 2. Fundamento Metodológico

Con la estructura general (Iteración 1) y la funcionalidad primaria (Iteración 2) ya resueltas, el roadmap de ADD para sistemas *greenfield* indica que las iteraciones siguientes deben **refinar los atributos de calidad que quedaron parcialmente abordados**.

Siguiendo el principio *"let risk be your guide"*, se eligen primero QA-1, QA-4 y QA-5 porque:
* Son los únicos escenarios **(H, H)** que siguen parciales tras la Iteración 2.
* Están fuertemente acoplados entre sí: los picos de carga (QA-5) ocurren durante disrupciones masivas, que es cuando el sistema no puede caerse (QA-4) y las actualizaciones deben llegar a tiempo (QA-1). Diseñarlos por separado llevaría a decisiones contradictorias.
* Condicionan la **topología de despliegue**, una decisión costosa de revertir que debe tomarse antes de refinar tácticas internas a cada servicio (Iteración 4).

---

### 3. Drivers Seleccionados

| Driver | Tipo | Fuerza que ejerce sobre el diseño |
|---|---|---|
| **QA-1** (Frescura < 5 min) | QA (H, H) | Exige reemplazar el sondeo de correos por una estrategia de ingesta escalable y garantizar que ningún evento se pierda en el camino. |
| **QA-4** (≤ 5 min/mes) | QA (H, H) | Exige eliminar los puntos únicos de falla que quedan (bases de datos y Kafka) con recuperación automática en segundos. |
| **QA-5** (Picos 5×) | QA (H, H) | Exige capacidad elástica y protección ante sobrecarga, manteniendo QA-1 y QA-2 durante el pico. |
| **QA-2 / QA-3** (Latencia) | QA (H, M) | Las tácticas de escalado deben sostener ≤ 800 ms y < 1,4 s bajo carga. |
| **QA-10** / **CON-4** (Multirregión) | QA (M, H) / Constraint | La topología de zonas y regiones debe quedar preparada para la operación global. |
| **CRN-3**, **CRN-11** | Concerns | Fallas de terceros y de la base de escritura no deben bloquear ni perder datos. |
| **CRN-10** | Concern | Caché del modelo de lectura para sostener la latencia en picos. |
| **CRN-12** | Concern | Publicación de eventos confiable y autocontenida entre Command y Query. |
| **CRN-7** | Concern | La arquitectura debe permitir **medir** el cumplimiento de QA-1 y QA-4. |

> **Criterio rector de la iteración:** Ningún punto único de falla, capacidad elástica y ningún evento perdido.
   
## Step 3: Elementos a refinar

### 1. Elementos Seleccionados

A diferencia de las iteraciones anteriores (el sistema completo en la Iteración 1; las capas internas de los servicios en la Iteración 2), en esta iteración se refinan los **elementos de los que depende el comportamiento en runtime**: la infraestructura, los datos, los conectores y los servicios que interactúan con sistemas externos.

| Elemento | Origen | Qué se refina | Drivers |
|---|---|---|---|
| **Infraestructura de despliegue** | Iteración 1 (solo "contenedores Multi-AZ") | Regiones, zonas de disponibilidad, nodos y balanceo de carga. Asignación de cada componente a la infraestructura. | QA-4, QA-5, QA-10, CON-4 |
| **Command DB y Read DB** | Iteración 2 (PostgreSQL y base documental) | Replicación, failover y particionado de los datos. | QA-4, QA-5 |
| **Bus de Eventos (Kafka)** | Iteración 1 | Replicación del broker y manejo de mensajes fallidos. | QA-4, CRN-11 |
| **Conector Trip Command → Trip Query** | Iteración 2 (evento `TripUpdated`) | Publicación confiable del evento y su contenido. | QA-1, QA-4, CRN-12 |
| **Email Ingestion Service** | Iteración 1 | Estrategia de detección de correos nuevos (no el parseo, que se difiere a la Iteración 4). | QA-1, QA-5, CON-5 |
| **Provider Integration Service** | Iteración 1 | Comportamiento ante proveedores lentos o caídos. | CRN-3, QA-1 |
| **Trip Query Service y clientes** | Iteraciones 1 y 2 | Caché del modelo de lectura y distribución del contenido estático. | QA-2, QA-3, CRN-10 |
| **API Gateway** | Iteración 1 | Protección ante sobrecarga. | QA-5 |

---

### 2. Tipo de Refinamiento

* **Asignación a infraestructura (*Allocation*):** Por primera vez se ubican los componentes sobre nodos físicos, zonas y regiones, lo que da origen a la **vista de despliegue**.
* **Replicación de elementos:** Se multiplican instancias de servicios, bases y broker para eliminar puntos únicos de falla.
* **Refinamiento de conectores:** Se redefine cómo se comunican Command y Query, y la ingesta con los sistemas externos.

---

### 3. Justificación Metodológica

Las tácticas de disponibilidad, escalabilidad y frescura actúan sobre **dónde corren** los componentes, **cuántas copias** existen y **cómo se comunican**, no sobre su lógica de negocio. Por eso se refinan la infraestructura, los datos y los conectores, mientras que el **modelo de dominio y la arquitectura en capas definidos en la Iteración 2 no se modifican**. Esto confirma que las decisiones estructurales previas eran correctas y mantiene la estabilidad del diseño.

---

### 4. Elementos a Refinar sobre la Vista C&C

```mermaid
flowchart TD
    subgraph CLIENTS [" Application Tier (Clientes Públicos) "]
        WEB["Front-End Web (RIA)"]
        MOB["Front-End Móvil (GPS)"]
    end

    subgraph PERIMETER [" API Tier (Perímetro Seguro) "]
        GW["API Gateway"]
        IDP["Identity Provider"]
    end

    subgraph BACKEND [" Product Services Tier (Red Privada) "]
        direction TB

        subgraph INGESTION [" Servicios de Ingesta "]
            EML["Email Ingestion"]
            PRV["Provider Integration"]
        end

        subgraph CORE [" Servicios de Negocio y Consulta "]
            CMD["Trip Command"]
            QRY["Trip Query"]
            ANA["Analytics Ingestion"]
        end

        BUS{{"Apache Kafka Event Bus"}}
    end

    subgraph DATA [" Data Tier (Persistencia Políglota) "]
        WDB[("Command DB (SQL)")]
        RDB[("Read DB / Cache")]
        SEC[("Secret Store (Cifrado)")]
        DW[("Almacén Analítico")]
    end

    subgraph EXTERNAL [" Sistemas Externos "]
        MAIL["Proveedores de Correo"]
        EXT["APIs Aerolíneas/Hoteles"]
    end

    WEB -->|"HTTPS + JWT"| GW
    MOB -->|"HTTPS + JWT"| GW
    GW -.->|"Valida token"| IDP
    GW -->|"Commands (REST)"| CMD
    GW -->|"Queries (REST)"| QRY

    EML <-->|"OAuth"| MAIL
    EML -->|"Lee tokens"| SEC
    PRV <-->|"APIs estándar"| EXT

    EML ==>|"ReservationDetected"| BUS
    PRV ==>|"ReservationDetected"| BUS
    BUS ==> CMD
    CMD ==>|"TripUpdated"| BUS
    BUS ==> QRY
    BUS ==> ANA

    CMD --> WDB
    QRY --> RDB
    ANA --> DW

    classDef refinar fill:#FAECE7,stroke:#D85A30,stroke-width:2px,color:#712B13
    class GW,EML,PRV,CMD,QRY,BUS,WDB,RDB refinar
```

> **Leyenda:** Los elementos resaltados son los que se refinan en esta iteración. Identity Provider, Secret Store, Analytics Ingestion y el Almacén Analítico se mantienen sin cambios (su refinamiento corresponde a la Iteración 4). La **infraestructura de despliegue**, que no aparece en esta vista porque es estructura de asignación, se refina por completo y se documentará en la vista de despliegue del Step 6.

## Step 4: Design concepts y alternativas descartadas

### 1. Enfoque de la Iteración

En esta iteración no se introducen nuevos estilos arquitectónicos: la estructura heterogénea de la Iteración 1 (multi-tier + microservicios + publish-subscribe) se mantiene. Los conceptos de diseño son **tácticas** del catálogo de Bass, Clements & Kazman y **patrones** que las implementan, aplicados sobre los elementos identificados en el Step 3.

---

### 2. Tabla de Decisiones de Diseño y Tácticas Aplicadas

| # | Decisión de Diseño | Patrón / Táctica | Rationale Arquitectónico | Drivers | ADR |
|---|---|---|---|---|---|
| D1 | **Ingesta de correos por notificaciones push** | Patrón: *Event notification* (webhooks / push de Gmail y Microsoft Graph) + Táctica Performance: *Manage sampling rate* | El proveedor de correo avisa cuando llega un mensaje nuevo, en lugar de consultar 15 M de casillas cada 5 min (50.000 consultas/s). Un **sondeo de reconciliación de baja frecuencia** (ej. cada 6 h) cubre notificaciones perdidas y proveedores sin push (IMAP). Se aplica el mismo criterio a los proveedores de viajes que ofrecen webhooks. | QA-1, QA-5, CON-3, CON-5 | ADR-015 |
| D2 | **Transactional Outbox** en Trip Command | Patrón: *Transactional Outbox* + Táctica Disponibilidad: *Transactions* | El viaje y su evento `TripUpdated` se guardan en la **misma transacción** de PostgreSQL (tabla `outbox`). Un proceso independiente (*Outbox Relay*) los publica en Kafka. Si el servicio cae, el evento queda persistido y se publica al recuperarse: ningún cambio se pierde. | QA-1, QA-4, CRN-12 | ADR-016 |
| D3 | **Eventos autocontenidos** | Patrón: *Event-Carried State Transfer* + Táctica Performance: *Maintain multiple copies of data* | `TripUpdated` transporta el estado completo del viaje. Trip Query actualiza su proyección sin consultar a Trip Command, eliminando el acoplamiento síncrono detectado en la Iteración 2. | QA-1, QA-4, CRN-12 | ADR-016 |
| D4 | **Consumidores idempotentes + reintentos + Dead Letter Queue** | Tácticas Disponibilidad: *Retry*, *Exception handling* | Kafka garantiza entrega *at-least-once*, por lo que un mensaje puede llegar dos veces. Cada consumidor registra los IDs de eventos procesados y descarta duplicados. Ante fallas transitorias se reintenta con *backoff* exponencial; si persisten, el mensaje pasa a una DLQ para revisión, sin bloquear la partición. | CRN-11, QA-4, CRN-6 | ADR-017 |
| D5 | **Circuit Breaker + Timeout + Bulkhead por proveedor** | Tácticas Disponibilidad: *Timeout*, *Removal from service* + Patrones: *Circuit Breaker*, *Bulkhead* | Cada llamada a un proveedor externo tiene tiempo máximo. Si un proveedor falla repetidamente, el circuito se abre y se dejan de enviar pedidos hasta que se recupere. Cada proveedor usa su propio pool de recursos: la caída de una aerolínea no agota los hilos de las demás. | CRN-3, QA-1, QA-4 | ADR-017 |
| D6 | **Replicación de datos y broker entre zonas** | Tácticas Disponibilidad: *Active redundancy*, *Passive redundancy*, *Heartbeat* | **Command DB:** PostgreSQL primario + réplica **sincrónica** en otra zona con failover automático (sin pérdida de datos confirmados). **Read DB:** réplicas activas en 3 zonas. **Kafka:** brokers en 3 zonas, factor de replicación 3 y mínimo de 2 réplicas confirmadas por escritura. | QA-4 | ADR-018 |
| D7 | **Degradación controlada** | Táctica Disponibilidad: *Degradation* | Si el camino de escritura falla, el panel sigue mostrando la última versión del itinerario y los eventos se acumulan en Kafka hasta la recuperación. El usuario nunca ve un error por una falla de ingesta. | QA-4 | ADR-018 |
| D8 | **Autoescalado horizontal** | Tácticas Performance: *Increase resources*, *Introduce concurrency* | API Gateway y Trip Query escalan por CPU / pedidos por segundo. Los consumidores de Kafka (Command, ingestores) escalan según el **lag** (mensajes pendientes), hasta el número de particiones del topic. | QA-5, QA-2 | ADR-019 |
| D9 | **Particionado por `traveler_id`** | Táctica Escalabilidad: *Partitioning (sharding)* | La Read DB y los topics de Kafka se particionan por viajero. La carga se distribuye entre nodos y se agregan particiones a medida que crece la base de 15 M de cuentas. | QA-5 | ADR-019 |
| D10 | **Rate limiting y load shedding priorizado** | Tácticas Performance: *Manage event rate*, *Prioritize events*, *Bound queue sizes* | Ante un pico extremo, el Gateway limita pedidos por usuario y, si se supera la capacidad, descarta primero el tráfico no crítico (ej. analítica, sincronizaciones manuales) para preservar la consulta del itinerario. | QA-5, QA-4 | ADR-019 |
| D11 | **Caché cache-aside + CDN** | Táctica Performance: *Maintain multiple copies of data* | Trip Query consulta primero un caché en memoria (Redis) invalidado por cada `TripUpdated`. El contenido estático de la web y la app se distribuye por CDN, reduciendo el tiempo de primer despliegue en móvil. | QA-2, QA-3, CRN-10 | ADR-019 |
| D12 | **Multirregión activo-activo con región "home"** | Tácticas Disponibilidad: *Active redundancy* (a nivel región) + Performance: *Reduce latency by locality* | Cada usuario tiene una región "home" donde se escriben sus datos, con réplica asíncrona en una región secundaria. Todas las regiones atienden tráfico. Si cae una región, sus usuarios se redirigen a la secundaria. | QA-10, CON-4, QA-4 | ADR-020 |
| D13 | **Observabilidad orientada a SLOs** | Tácticas Disponibilidad: *Monitor*, *Heartbeat* | Métricas, trazas distribuidas y alertas sobre: disponibilidad mensual, lag de Kafka y **frescura de punta a punta**. Cada evento lleva el timestamp de origen en la fuente externa, lo que permite medir directamente el tiempo hasta que se refleja en el panel. | CRN-7, QA-1, QA-4 | ADR-021 |

---

### 3. Alternativas Descartadas y Justificación Técnica (Trade-offs)

#### 1. Sondeo periódico de todas las casillas (vs. D1)
* **Pros:** Simple y universal: funciona con cualquier proveedor.
* **Por qué se descarta:** Requiere ~50.000 consultas/s, excede los límites de uso de los proveedores y la mayoría devuelve "sin novedades". Reducir la frecuencia para bajar la carga rompe directamente QA-1.

#### 2. Escritura dual o transacción distribuida (2PC) entre PostgreSQL y Kafka (vs. D2)
* **Pros:** La escritura dual es la opción más simple; 2PC garantiza atomicidad.
* **Por qué se descarta:** La escritura dual pierde eventos si el servicio cae entre ambos pasos (CRN-12). El 2PC no es soportado de forma nativa por Kafka, bloquea recursos mientras coordina y acopla la disponibilidad de la base con la del broker (QA-4).

#### 3. Backups periódicos con restauración manual (vs. D6)
* **Pros:** Bajo costo de infraestructura.
* **Por qué se descarta:** Restaurar demora horas; una sola recuperación manual de ~15 min consume tres meses del presupuesto de inactividad (Step 1, sección 4).

#### 4. Capacidad fija dimensionada para el pico (vs. D8)
* **Pros:** Sin complejidad de autoescalado.
* **Por qué se descarta:** Paga capacidad ociosa la mayor parte del tiempo y aun así falla si la disrupción supera el pico estimado (el 5× es un supuesto).

#### 5. Topologías multirregión alternativas (vs. D12)

| Opción | Pros | Por qué se descarta |
|---|---|---|
| **Una sola región, Multi-AZ** | Simple, sin replicación entre regiones | La caída de una región completa viola QA-4; usuarios lejanos no cumplen QA-2 / QA-3 (CON-4). |
| **Multirregión activo-pasivo** | Sin conflictos de escritura | La región pasiva queda ociosa y el failover regional es lento; no mejora la latencia global. |
| **Multirregión activo-activo con escritura en cualquier región** | Máxima disponibilidad y localidad | Escrituras concurrentes del mismo viaje en dos regiones generan conflictos que contradicen la consistencia transaccional elegida para la deduplicación (ADR-013, CRN-6). |

La región "home" combina lo mejor: todas las regiones atienden tráfico, pero las escrituras de un viajero ocurren en un único lugar.

#### 6. Reintentos sin límite ante proveedores externos (vs. D5)
* **Pros:** Ninguna actualización se descarta.
* **Por qué se descarta:** Ante un proveedor caído, los reintentos acumulados agotan hilos y conexiones (fallas en cascada) y amplifican la carga justo cuando el proveedor intenta recuperarse.

---

### 4. Costo Explícito y Riesgos Asumidos

> * **Mayor complejidad y costo operativo:** Más réplicas, más regiones y nuevos componentes (Outbox Relay, Redis, stack de monitoreo). Se acepta porque QA-4 y QA-5 son innegociables.
> * **Pérdida acotada ante caída total de una región:** La réplica entre regiones es asíncrona, por lo que podrían perderse los últimos segundos de cambios de esa región. Es aceptable: la réplica sincrónica entre zonas cubre las fallas frecuentes, y los cambios perdidos se recuperan por el sondeo de reconciliación (D1).
> * **Dependencia de los mecanismos push de los proveedores:** Las suscripciones de notificación vencen y deben renovarse periódicamente. Se registra como nuevo concern.
> * **Datos levemente desactualizados en caché:** Acotado por la invalidación por evento y dentro de la cota de 5 minutos de QA-1.

## Paso 5 — Instanciación de elementos y responsabilidades

## Paso 6 — Vistas y decisiones registradas

## Paso 7 — Análisis y revisión de drivers (kanban)
| Driver | No abordado | Parcialmente | Completamente | Decisión |
|---|---|---|---|---|
