## Step 1: Review inputs

En esta segunda iteración se parte del estado del *Design Kanban* obtenido al finalizar la Iteración 1:

| Categoría | Contenido / Alcance |
|---|---|
| **Design Purpose** | Diseñar las estructuras internas de software, modelo de dominio y contratos de interfaz para soportar la funcionalidad primaria y permitir la construcción del prototipo ejecutable (MVP). |
| **Primary Functionality** | **UC1:** Sondear y escanear correos para agregar reservas automáticamente.<br>**UC4:** Visualizar reservas agrupadas por viaje.<br>**UC9:** Obtener detalles, cambios y cancelaciones desde terceros vía API estándar. |
| **QA Scenarios a considerar** | **QA-1:** Frescura de datos reflejada en < 5 min.<br>**QA-2 / QA-3:** Latencia web < 800 ms y móvil < 1,4 s.<br>**QA-8:** Interoperabilidad estricta con mensajes de terceros. |
| **Constraints aplicadas** | **CON-1:** Acceso multiplataforma (web y móvil).<br>**CON-2:** Uso de APIs estándar para integración con terceros. |
| **Concerns a resolver** | **CRN-5:** Definición de contratos formales (OpenAPI para REST y AsyncAPI para eventos) antes de codificar. En esta iteración se identifican las interfaces; la especificación formal se completa en la Iteración 4.<br>**CRN-6:** Lógica para unificar reservas repetidas (evitar duplicados entre correo y APIs). |

## Step 2: Iteration goal

* **Iteration Goal:** **Definir las estructuras de software internas, el modelo de dominio y los contratos de interfaz que soportan la funcionalidad primaria (UC1, UC4 y UC9).**

### Justificación Metodológica 
 Una vez definido el esqueleto general en la Iteración 1, la arquitectura debe establecer las **unidades de implementación**:  
  la descomposición en capas de software, las clases conceptuales del negocio y los contratos formales entre componentes. Sin un  
  **Modelo de Dominio** estructurado y contratos claros, la implementación del prototipo carecería de cohesión y trazabilidad con 
  los requerimientos.  

## Step 3: Elementos a refinar

Se refinan los componentes de back-end identificados en la Iteración 1 que soportan el camino vertical del MVP:

1. **Trip Command Service:** Servicio de escritura que encapsula el modelo de dominio, valida reglas de negocio y unifica reservas repetidas.
2. **Trip Query Service:** Servicio de lectura que gestiona el modelo desnormalizado para consultas rápidas desde web y móvil.
3. **Email Ingestion Service** y **Provider Integration Service:** en esta iteración solo se define el evento que publican (`ReservationDetected`), que es la entrada del camino de consolidación. Su estructura interna (parseo de correos y adaptadores por proveedor) se refina en la Iteración 4.

* **Tipo de refinamiento:** Descomposición interna en capas de software (*Layers*) y diseño del modelo conceptual de dominio.

## Step 4: Design concepts

Para estructurar internamente los servicios de back-end y definir las unidades de implementación (clases, capas y contratos), se seleccionan dos conceptos de diseño fundamentales:

| Concepto de Diseño | Tipo | Drivers que atiende | Rationale Arquitectónico |
|---|---|---|---|
| **Modelo de Dominio (*Domain Model*)** | Modelado Conceptual | UC1, UC4, UC9, CRN-6 | Modela las entidades del negocio (`Viaje`, `Reserva`). Se implementa con **entidades ricas** en el Command Service para encapsular la lógica que unifica reservas repetidas por PNR. |
| **Persistencia Políglota** | Táctica Performance: *Maintain multiple copies of data* | QA-2, QA-3, CRN-6 | PostgreSQL (ACID) en Command para consolidar sin duplicados, y base documental en Query para leer sin *JOINs*. Ver ADR-013. |
| **Clientes SPA y Móvil** | Reference Architecture: *Rich Client Application* | CON-1, QA-2, QA-3 | Los clientes cargan la interfaz una vez y solo piden JSON al API Gateway. Ver ADR-010. |
| **Documentación de Interfaces** | Contratos de interfaz | CRN-5 | Identificación de los endpoints REST y eventos. Ver ADR-014 (reemplazado por ADR-026 en la Iteración 4). |

## Step 5: Instanciación

En este paso bajamos los conceptos teóricos a decisiones técnicas concretas para cada servicio, definiendo las tecnologías elegidas y las alternativas descartadas (Filminas 34 y 35):

### 1. Decisiones de Instanciación Tecnológica

1. **Ubicación del Modelo de Dominio:**
   * El **Domain Model** rico (con entidades, invariantes y reglas de negocio) se ubica **exclusivamente en el Trip Command Service** (escritura).
   * El **Trip Query Service** (lectura) no contiene lógica de negocio pesada; maneja únicamente proyecciones desnormalizadas (*DTOs*) orientadas a la respuesta inmediata.

2. **Estrategia de Persistencia Políglota (Command vs. Query):**
   * **Command Side (Escritura) → Base Relacional (PostgreSQL):**
     * *Elegida:* Garantiza transacciones **ACID** estrictas para asegurar que la consolidación del viaje y la unificación de reservas repetidas sean atómicas e íntegras.
     * *Descartada:* Base NoSQL para escribir, porque carece de transacciones ACID nativas multigranularidad, lo que complicaría evitar condiciones de carrera ante eventos concurrentes.
   * **Query Side (Lectura) → Base No Relacional / Documental (MongoDB o Redis):**
     * *Elegida:* Guarda el itinerario como un único documento JSON precalculado por viaje. Las consultas del panel web y móvil se resuelven en `O(1)` por clave sin *JOINs*, cumpliendo holgadamente la cota de 800 ms (QA-2 y QA-3).
     * *Descartada:* Base relacional para leer, porque múltiples consultas concurrentes con *JOINs* entre tablas de vuelos, hoteles y autos degradarían la latencia del panel bajo picos de carga.

3. **Eventos y Topics en Apache Kafka:**
   * **Topic `ReservationDetected`:** Publicado por el conector de correos y los adaptadores de APIs externas ante nuevas reservas.
   * **Topic `TripUpdated`:** Publicado por el Command Service en un topic particionado por la clave `traveler_id`, asegurando el orden cronológico estricto de eventos por viajero.

4. **Documentación de APIs y Eventos:**
   * **APIs REST:** Expuestas en formato JSON y documentadas interactivamente con **Swagger / OpenAPI** para facilitar la exploración y pruebas del prototipo (`/swagger-ui`).
   * **Eventos asíncronos:** Mensajes estandarizados en formato JSON con esquemas claros y consistentes.

5. **Táctica de Modificabilidad: Externalizar Configuraciones (*Externalize Configurations*):**
   * Todos los parámetros variables (cadenas de conexión a bases de datos, direcciones de Kafka, puertos y secretos) se desacoplan del código fuente y se inyectan mediante variables de entorno (Filmina 35).

## Step 6: Vistas e interfaces identificadas

### 1. Modelo de Dominio 

```mermaid
classDiagram
    class Viajero {
        +UUID id
        +String nombre
        +String email
    }

    class Viaje {
        +UUID id
        +UUID viajeroId
        +String nombre
        +Date fechaInicio
        +Date fechaFin
        +EstadoViaje estado
        +agregarOActualizarReserva(Reserva r)
        +unificarReservasRepetidas()
        +verificarCompletitud()
    }

    class Reserva {
        <<abstract>>
        +UUID id
        +String codigoConfirmacionPNR
        +String proveedor
        +EstadoReserva estado
        +FuenteReserva fuente
        +DateTime fechaCreacion
        +esMismaReserva(Reserva otra)
    }

    class ReservaVuelo {
        +String numeroVuelo
        +String origenAeropuerto
        +String destinoAeropuerto
        +DateTime fechaSalida
        +DateTime fechaLlegada
    }

    class ReservaAlojamiento {
        +String nombreHotel
        +String direccion
        +DateTime checkIn
        +DateTime checkOut
    }

    class ReservaTransporte {
        +String tipoTransporte
        +String lugarRetiro
        +DateTime fechaRetiro
    }

    class EstadoViaje {
        <<enumeration>>
        PLANIFICADO
        EN_CURSO
        COMPLETADO
        ARCHIVADO
    }

    class FuenteReserva {
        <<enumeration>>
        CORREO
        API_EXTERNA
        MANUAL
    }

    Viajero "1" --> "*" Viaje : es titular de
    Viaje "1" *-- "*" Reserva : contiene
    Reserva <|-- ReservaVuelo : especializa
    Reserva <|-- ReservaAlojamiento : especializa
    Reserva <|-- ReservaTransporte : especializa
    Viaje ..> EstadoViaje : usa
    Reserva ..> FuenteReserva : clasifica por
```

---

### 2. Vista de Módulos 

```mermaid
flowchart TD
    subgraph API_LAYER [" 1. Capa de API (API Layer) "]
        CTRL["«controller»<br/>TripCommandController<br/>(Endpoints REST)"]
        CONS["«event consumer»<br/>ReservationEventsConsumer<br/>(Escucha Kafka)"]
        DTO["«DTO»<br/>Data Transfer Objects"]
    end

    subgraph BUSINESS_LAYER [" 2. Capa de Negocio (Business Layer) "]
        SRV["«service»<br/>TripService<br/>(Coordinador de Aplicación)"]
        DOM["«entities»<br/>Domain Model<br/>(Viaje, Reserva, Reglas)"]
        PUB["«event publisher»<br/>TripEventPublisher<br/>(Emisor de Eventos)"]
    end

    subgraph DATA_LAYER [" 3. Capa de Datos (Data Layer) "]
        REP["«repository»<br/>TripRepository<br/>(Interfaz de Persistencia)"]
        SQL[("Base de Datos Relacional<br/>(PostgreSQL - ACID)")]
    end

    subgraph CONFIG [" Configuración "]
        CFG["«config»<br/>EnvironmentConfig<br/>(Variables de entorno)"]
    end

    CTRL -->|"mapea a"| DTO
    CTRL -->|"invoca"| SRV
    CONS -->|"deserializa y llama"| SRV
    SRV -->|"aplica reglas en"| DOM
    SRV -->|"persiste mediante"| REP
    SRV -->|"notifica cambios con"| PUB
    REP -->|"consultas SQL"| SQL
    PUB -->|"Publica en topic"| KAFKA{{"Kafka: TripUpdated"}}
    CFG -.->|"inyecta configuración"| REP
    CFG -.->|"inyecta configuración"| PUB
```

---

### 3. Diagrama de Secuencia: Consolidación Automática de Reservas 

```mermaid
sequenceDiagram
    autonumber
    actor BusIn as Kafka (Topic: ReservationDetected)
    participant Cons as ReservationEventsConsumer
    participant Srv as TripService
    participant Rep as TripRepository
    participant Ent as Viaje (Domain Entity)
    participant Pub as TripEventPublisher
    actor BusOut as Kafka (Topic: TripUpdated)

    BusIn->>Cons: Mensaje JSON de reserva detectada
    Cons->>Srv: procesarReservaDetectada(reservaDTO)
    Srv->>Rep: buscarViajePorFechas(viajeroId, fechas)
    Rep-->>Srv: instancia de Viaje existente (o crea nueva instancia)

    Srv->>Ent: agregarOActualizarReserva(nuevaReserva)
    Note over Ent: Aplica regla de negocio (CRN-6):<br/>Compara código PNR.<br/>Si ya existe, actualiza datos.<br/>Si es nueva, la incorpora al itinerario.

    Srv->>Rep: guardarViaje(viajeModificado)
    Rep-->>Srv: Confirmación transaccional SQL (ACID)

    Srv->>Pub: publicarViajeActualizado(viajeId, travelerId)
    Pub->>BusOut: Emite evento "TripUpdated" (Partition Key: travelerId)
```

---

### 4. Interfaces Identificadas 

| Elemento | Interfaz / Endpoint | Tipo | Descripción |
|---|---|---|---|
| `TripCommandController` | `POST /v1/viajes` | REST Externa | Crea un viaje manualmente. Retorna `201 Created` o `400 Bad Request`. |
| `TripCommandController` | `POST /v1/viajes/{id}/reservas` | REST Externa | Agrega reserva manual al viaje (UC3). Retorna `200 OK` o `404 Not Found`. |
| `TripQueryController` | `GET /v1/viajes/{id}` | REST Externa | Consulta del itinerario consolidado (< 800 ms) (UC4). Retorna `200 OK` con JSON optimizado. |
| `ReservationEventsConsumer` | `onMessage(ReservationDetectedEvent)` | Evento Asíncrono | Consume reservas detectadas por workers de correo y adaptadores. |
| `TripService` | `procesarReservaDetectada(ReservaDTO)` | Método Interno | Orquesta búsqueda del viaje, llamada al dominio y persistencia. |
| `Viaje` (Entidad) | `agregarOActualizarReserva(Reserva)` | Método de Dominio | Unifica reservas repetidas por PNR (CRN-6). |
| `TripEventPublisher` | `publicarViajeActualizado(UUID, UUID)` | Evento Asíncrono | Emite `TripUpdated` particionado por `traveler_id`. |

###  Decisiones registradas (ADRs)

- ADR-010: clientes web y móvil (SPA y app móvil desacoplada)
- ADR-011: modelo de dominio rico con agregador raíz Viaje en Command Service
- ADR-012: arquitectura de referencia Service Application en capas
- ADR-013: persistencia políglota (PostgreSQL en Command y base documental en Query)
- ADR-014: documentación de APIs REST con Swagger/OpenAPI

## Step 7: Análisis y Design Kanban

En este paso final revisamos el cumplimiento del objetivo de la iteración, actualizamos el tablero *Design Kanban* a partir del estado dejado por la Iteración 1 y dejamos fijado el hito del prototipo ejecutable (MVP).

---

### 1. Revisión del Objetivo y Alcance de la Iteración

* **¿Se cumplió el Iteration Goal?**
  **SÍ.** Se definieron las estructuras internas de los servicios que soportan la funcionalidad primaria: el **Modelo de Dominio rico** con `Viaje` como raíz del agregado, la arquitectura de referencia **Service Application** (API Layer → Business Layer → Data Layer), la persistencia políglota (PostgreSQL en Command y base documental en Query) y las interfaces REST y de eventos.

* **Hito de la Iteración (Milestone MVP):**
  **El diseño ya es suficiente para construir el camino vertical del prototipo:** recibir una reserva simulada (correo o API), consolidarla en el viaje sin duplicados, persistirla en la base relacional, emitir el evento a Kafka y servir el itinerario consolidado.

* **¿Qué quedó pendiente?**
  La descomposición interna de **Email Ingestion** y **Provider Integration** (parseo de correos y adaptadores por proveedor) y la redacción formal de los contratos OpenAPI/AsyncAPI.

---

### 2. Estado del Design Kanban

El progreso del backlog tras la Iteración 2 queda reflejado en las tres columnas:

| Not Yet Addressed (Aún no abordados) | Partially Addressed (Parcialmente abordados) | Completely Addressed (Completamente abordados) |
|---|---|---|
| **UC2** (Filtrar remitentes)<br>**UC5** (Archivar viajes)<br>**UC6** (Agencia preferida)<br>**UC7** (Compartir itinerario)<br>**UC8** (Consultas de analítica)<br>**QA-7** (Seguridad itinerarios)<br>**QA-9** (Nuevos transportes)<br>**QA-10** (Multirregión fino)<br>**QA-11** (Usabilidad GPS)<br>**CON-4** (Operación global multirregión)<br>*Módulo avanzado (2da entrega)* | **UC1** (Ingesta correos - consolidación diseñada, falta parseo interno)<br>**UC3** (Gestión manual - endpoint de alta definido)<br>**UC4** (Visualizar viajes - modelo de lectura documental)<br>**UC9** (Ingesta APIs - consolidación diseñada, faltan adaptadores)<br>**QA-1** (Frescura < 5 min - bus asíncrono)<br>**QA-2** (Latencia web < 800 ms - lectura sin JOINs)<br>**QA-3** (Latencia móvil < 1,4 s - payload JSON precalculado)<br>**QA-4** (Disponibilidad 99,988 % - aislamiento fallas)<br>**QA-5** (Escalabilidad 15M - particionado por viajero)<br>**QA-6** (Seguridad correos - secret store)<br>**QA-8** (Interoperabilidad APIs - wrapper macro)<br>**CRN-2** (Aislar analítica - pipeline separado)<br>**CRN-3** (Resiliencia terceros - buffer eventos)<br>**CRN-4** (Custodia de datos - cifrado)<br>**CRN-5** (Contratos - interfaces identificadas, falta especificación formal)<br>**CRN-7** (Observabilidad)<br>**CON-3** (Interoperabilidad correo y redes) | **CRN-1** (Establecer la estructura general del sistema)<br>**CRN-6** (Deduplicación - regla en el agregado `Viaje`)<br>**CON-1** (Acceso web y móvil)<br>**CON-2** (Uso de APIs estándar)<br>**CON-5** (Autorización explícita OAuth) |

---

### 3. Nuevas Preocupaciones Detectadas (New Concerns)

* **CRN-10 (Estrategia de Caché y Replicación):** Para que el panel responda en menos de 800 ms bajo picos masivos, se requiere diseñar la capa de caché en memoria del modelo de lectura.
* **CRN-11 (Manejo de Errores y Reintentos en Kafka):** Políticas de reintento ante caídas transitorias de la base de escritura (*Dead Letter Queues* y reintentos con retraso exponencial).

---

### 4. Próxima Iteración (Hacia la Iteración 3)

* **Objetivo de la Iteración 3:** Atender los atributos de calidad más exigentes de runtime: **disponibilidad, escalabilidad y frescura** (QA-4, QA-5 y QA-1), diseñando las tácticas de redundancia, tolerancia a fallas, escalado y resiliencia de la infraestructura.