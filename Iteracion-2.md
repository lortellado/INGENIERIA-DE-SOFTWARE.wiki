## Step 1: Review inputs

En esta segunda iteración se parte del estado del *Design Kanban* obtenido al finalizar la Iteración 1:

| Categoría | Contenido / Alcance |
|---|---|
| **Design Purpose** | Diseñar las estructuras internas de software, modelo de dominio y contratos de interfaz para soportar la funcionalidad primaria y permitir la construcción del prototipo ejecutable (MVP). |
| **Primary Functionality** | **UC1:** Sondear y escanear correos para agregar reservas automáticamente.<br>**UC4:** Visualizar reservas agrupadas por viaje.<br>**UC9:** Obtener detalles, cambios y cancelaciones desde terceros vía API estándar. |
| **QA Scenarios a considerar** | **QA-1:** Frescura de datos reflejada en < 5 min.<br>**QA-2 / QA-3:** Latencia web < 800 ms y móvil < 1,4 s.<br>**QA-8:** Interoperabilidad estricta con mensajes de terceros. |
| **Constraints aplicadas** | **CON-1:** Acceso multiplataforma (web y móvil).<br>**CON-2:** Uso de APIs estándar para integración con terceros. |
| **Concerns a resolver** | **CRN-5:** Documentación de APIs con Swagger/OpenAPI y eventos Kafka en JSON.<br>**CRN-6:** Lógica para unificar reservas repetidas (evitar duplicados entre correo y APIs). |

## Step 2: Iteration goal

* **Iteration Goal:** **Definir las estructuras de software internas, el modelo de dominio y los contratos de interfaz que soportan la funcionalidad primaria (UC1, UC4 y UC9).**

### Justificación Metodológica 
 Una vez definido el esqueleto general en la Iteración 1, la arquitectura debe establecer las **unidades de implementación**:  
  la descomposición en capas de software, las clases conceptuales del negocio y los contratos formales entre componentes. Sin un  
  **Modelo de Dominio** estructurado y contratos claros, la implementación del prototipo carecería de cohesión y trazabilidad con 
  los requerimientos.  

  ## Step 3: Elementos a refinar                                                                                                
                                                                                                                                  
    Se refinan los componentes de back-end identificados en la Iteración 1 que soportan el camino vertical del MVP:               
                                                                                                                                  
    1. **Trip Command Service:** Servicio de escritura que encapsula el modelo de dominio, valida reglas de negocio y unifica     
  reservas repetidas.                                                                                                             
    2. **Trip Query Service:** Servicio de lectura que gestiona el modelo desnormalizado para consultas rápidas desde web y móvil.
    3. **Email Ingestion Service:** Servicio que procesa correos y emite eventos de reservas detectadas.                          
    4. **Provider Integration Service:** Adaptador de integración con APIs externas de aerolíneas y hoteles.                      
                                                                                                                                  
    * **Tipo de refinamiento:** Descomposición interna en capas de software (*Layers*) y diseño del modelo conceptual de dominio. 

---

## Step 4: Design concepts y alternativas

Para estructurar internamente estos servicios y dotarlos de unidades de implementación claras (clases, capas y contratos), se eligen dos conceptos de diseño fundamentales:

### 1. Conceptos de Diseño Seleccionados

| Design Concept | Tipo | Rationale Arquitectónico  |
| :--- | :--- | :--- |
| **Modelo de Dominio (Domain Model)** | Concepto de Modelado | **"No hay atajos":** Define las entidades del negocio, sus atributos y comportamientos. Establece un vocabulario común entre el negocio y el código, y sirve de base contractual para diseñar los esquemas de datos (OpenAPI y AsyncAPI). Se implementa con **entidades ricas** en el Command Service que concentran la lógica de consolidación y unificación de reservas repetidas. |
| **Arquitectura de Referencia: Service Application** | Reference Architecture | Arquitectura en capas para servicios de back-end sin interfaz de usuario propia. Descompone cada microservicio en cuatro capas lógicas de alta cohesión:<br>1. **API Layer (Controllers):** Expone endpoints REST y mapea peticiones HTTP a DTOs.<br>2. **Business Layer (Services):** Ejecuta la lógica de negocio y coordina las entidades.<br>3. **Data Access Layer (Repositories):** Encapsula las consultas a base de datos.<br>4. **Event Processors:** Módulos que producen y consumen eventos desde Kafka. |

---

### 2. Alternativas Descartadas
* **Domain Model — Sin alternativas viables ("No hay atajos"):**
  En el diseño de software no existe un reemplazo al modelado formal del dominio. Omitir el modelo de dominio no es una decisión arquitectónica válida: si el equipo no lo diseña formalmente, el modelo termina emergiendo de manera caótica y fragmentada en el código, generando deuda técnica inmediata y dificultando la comprensión del negocio.
* **Service Application — Sin alternativas descartadas:**
  Esta arquitectura de referencia en capas (Controller → Service → Repository) es el estándar natural e indiscutido para microservicios de back-end sin interfaz gráfica que exponen endpoints y consumen eventos.

## Step 5: Instanciación

En este paso bajamos el modelo conceptual y la arquitectura en capas a decisiones técnicas concretas para cada servicio, discutiendo las alternativas descartadas:

---

### 1. Decisiones de Instanciación

1. **Ubicación del Modelo de Dominio:**
   * El **Domain Model** rico (con reglas de negocio y validaciones) se ubica **exclusivamente en el Trip Command Service** (escritura).
   * El **Trip Query Service** (lectura) no contiene lógica de negocio pesada; maneja únicamente vistas y proyecciones desnormalizadas (*DTOs*) optimizadas para respuesta rápida.

2. **Estrategia de Persistencia y Bases de Datos:**
   * **Command Side (Escritura): Base de Datos Relacional (SQL / PostgreSQL).**
     * *Por qué:* Garantiza transacciones **ACID** estrictas. Asegura que la creación de un viaje y la unificación de reservas ocurran de forma atómica y consistente, sin riesgo de datos corruptos.
     * * Alternativa descartada: Base de datos NoSQL para el Command side.* Se descarta porque la consistencia eventual o la falta de transacciones ACID en el modelo de escritura complicaría enormemente garantizar que reservas concurrentes no se dupliquen o pisen.
   * **Query Side (Lectura): Base de Datos No Relacional / Documental (ej. MongoDB o Redis).**
     * *Por qué:* Guarda el itinerario completo como un único documento JSON precalculado por viaje y usuario. Responder una consulta web o móvil no requiere hacer costosos *JOINs* entre tablas relacionales, permitiendo cumplir holgadamente la cota de 800 ms (QA-2/QA-3).
     * * Alternativa descartada: Base relacional para el Query side.* Se descarta porque bajo una carga de 2 millones de usuarios activos semanales, múltiples *JOINs* concurrentes sobre tablas de vuelos, hoteles y autos degradarían la latencia del panel.

3. **Eventos de Dominio y Topics en Apache Kafka:**
   * **Topic `ReservationDetected`:** Publicado por el conector de correos y el de APIs de aerolíneas cuando encuentran un pasaje.
   * **Topic `TripUpdated`:** Publicado por el Command Service en un único topic particionado por `traveler_id`. La clave por usuario garantiza el orden secuencial estricto de los eventos de cada viajero y permite aplicar *log compaction* para reconstruir el estado del viaje.

4. **Enfoque Contract-First / Spec-driven (Requerimiento del TPE):**
   * Todas las APIs REST del sistema se especifican y documentan formalmente con **OpenAPI 3.0 (Swagger)** antes de escribir código.
   *  Los eventos del bus de mensajería se especifican mediante formatos JSON estándar con sus campos obligatorios (sin           
  │ herramientas adicionales).

5. **Táctica de Modificabilidad: Externalizar Configuraciones (*Externalize Configurations*):**
   * Siguiendo la táctica oficial de la filmina 35, todos los parámetros variables (cadenas de conexión a la base de datos, credenciales y endpoints del broker) se extraen del código y se manejan mediante **variables de entorno**, permitiendo ejecutar el prototipo tanto en desarrollo local como en la nube sin cambiar una sola línea de código.

6. **Estructura Interna de Código (Service Application en cada microservicio):**
   * **Controllers:** Reciben peticiones HTTP y traducen DTOs.
   * **Services:** Coordinan las operaciones de negocio.
   * **Entities (Domain):** Encapsulan las reglas de negocio del viaje.
   * **Repositories:** Gestionan el acceso a los datos (SQL / NoSQL).

---

### 2. Nuevas Preocupaciones Arquitectónicas Generadas (New Concerns), este nivel de detalle técnico revela nuevas tareas para el backlog:
* **CRN-7 (Testing Unitario e Integración):** Necesidad de implementar pruebas unitarias sobre las entidades de dominio y pruebas de integración para los repositorios de persistencia.
* **CRN-8 (Documentación y Validación de Contratos):** Mantener sincronizadas las especificaciones OpenAPI y AsyncAPI con las implementaciones reales.
* **CRN-9 (Configuración de Contenedores para el Prototipo):** Armar los scripts de despliegue (`docker-compose`) con las variables de entorno para levantar el entorno local del prototipo.

## Step 6: Sketch de vistas e interfaces identificadas

En este paso definimos la estructura interna del código: el **Modelo de Dominio** (clases del negocio), la **Vista de Módulos** en capas (arquitectura de carpetas y componentes) y el **Diagrama de Secuencia** que muestra cómo interactúan las clases ante un caso de uso real.

---

### 1. Modelo de Dominio (Domain Model — Filmina 36)

El modelo de dominio representa los conceptos del negocio de Trotamundos. Se implementa con **entidades ricas** en el *Trip Command Service*, donde la entidad principal `Viaje` contiene la lógica para consolidar y unificar reservas repetidas:

```mermaid
classDiagram
    class Viajero {
        +UUID id
        +String nombre
        +String email
    }

    class Viaje {
        +UUID id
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
    Reserva <|-- ReservaVuelo : hereda
    Reserva <|-- ReservaAlojamiento : hereda
    Reserva <|-- ReservaTransporte : hereda
    Viaje ..> EstadoViaje : usa
    Reserva ..> FuenteReserva : proviene de
```

* **Por qué importa:** La clase `Viaje` es el agregador raíz (*Aggregate Root*). Cuando llega un pasaje nuevo, el viaje revisa si ya existe una reserva con el mismo código `codigoConfirmacionPNR` (mediante el método `esMismaReserva`) y la actualiza en vez de duplicarla.

---

### 2. Vista de Módulos del Trip Command Service (Capas de la Service Application — Filmina 37)

Siguiendo la arquitectura de referencia *Service Application*, el código del servicio de escritura se divide en capas estrictas:

```mermaid
flowchart TD
    subgraph API_LAYER [" 1. Capa de API (API Layer) "]
        CTRL["«controller»<br/>TripCommandController<br/>(Endpoints REST)"]
        CONS["«event consumer»<br/>ReservationEventsConsumer<br/>(Escucha Kafka)"]
        DTO["«DTO»<br/>Data Transfer Objects"]
    end

    subgraph BUSINESS_LAYER [" 2. Capa de Negocio (Business Layer) "]
        SRV["«service»<br/>TripService<br/>(Coordina la lógica)"]
        DOM["«entities»<br/>Domain Model<br/>(Viaje, Reserva, etc.)"]
        PUB["«event publisher»<br/>TripEventPublisher<br/>(Publica en Kafka)"]
    end

    subgraph DATA_LAYER [" 3. Capa de Datos (Data Layer) "]
        REP["«repository»<br/>TripRepository<br/>(Interfaz de persistencia)"]
        SQL[("Base de Datos Relacional<br/>(SQL)")]
    end

    subgraph CONFIG [" Configuración "]
        CFG["«config»<br/>EnvironmentConfig<br/>(Variables de entorno)"]
    end

    %% Relaciones entre capas
    CTRL -->|"usa DTOs"| DTO
    CTRL -->|"invoca"| SRV
    CONS -->|"deserializa y llama"| SRV
    SRV -->|"aplica reglas en"| DOM
    SRV -->|"guarda / busca en"| REP
    SRV -->|"emite cambios con"| PUB
    REP -->|"SQL transaccional"| SQL
    PUB -->|"Publica en topic"| KAFKA{{"Kafka: TripUpdated"}}
    CFG -.->|"inyecta configuración a"| REP
    CFG -.->|"inyecta configuración a"| PUB
```

* **Estructura limpia:** Los controladores y consumidores no tienen lógica SQL ni tocan tablas; solo coordinan peticiones hacia el `TripService`.

---

### 3. Diagrama de Secuencia: Consolidación de Reserva Automática 

Este diagrama modela el flujo exacto cuando llega una reserva por correo (UC1) o por API externa (UC9):

```mermaid
sequenceDiagram
    autonumber
    actor Bus as Kafka (Topic: ReservationDetected)
    participant Cons as ReservationEventsConsumer
    participant Srv as TripService
    participant Rep as TripRepository
    participant Ent as Viaje (Domain Entity)
    participant Pub as TripEventPublisher
    actor BusOut as Kafka (Topic: TripUpdated)

    Bus->>Cons: Mensaje JSON de reserva detectada
    Cons->>Srv: procesarReservaDetectada(reservaDTO)
    Srv->>Rep: buscarViajePorFechas(viajeroId, fechas)
    Rep-->>Srv: instancia de Viaje (o crea nuevo)

    Srv->>Ent: agregarOActualizarReserva(nuevaReserva)
    Note over Ent: Verifica si existe el PNR.<br/>Si existe, actualiza.<br/>Si no, agrega al listado.

    Srv->>Rep: guardarViaje(viajeModificado)
    Rep-->>Srv: Confirmación de guardado SQL (ACID)

    Srv->>Pub: publicarViajeActualizado(viajeId, travelerId)
    Pub->>BusOut: Enviar evento "TripUpdated" (Key: travelerId)
```

---

### 4. Interfaces Identificadas 

Siguiendo el enfoque Spec-driven, las interfaces formales derivadas de esta iteración son:

| Elemento | Método / Endpoint | Descripción y Códigos de Respuesta |
|---|---|---|
| `TripCommandController` (API Externa REST) | `POST /v1/viajes` | Crea un viaje manualmente (UC3). Retorna `201 Created` con el ID del viaje o `400 Bad Request`. |
| `TripCommandController` (API Externa REST) | `POST /v1/viajes/{id}/reservas` | Agrega una reserva manual al viaje (UC3). Retorna `200 OK` o `404 Not Found`. |
| `TripQueryController` (API Externa REST) | `GET /v1/viajes/{id}` | Devuelve el itinerario consolidado para la web o móvil en < 800 ms (UC4). Retorna `200 OK` con JSON del viaje. |
| `TripService` (Interfaz Interna) | `procesarReservaDetectada(reservaDTO)` | Orquesta la búsqueda del viaje, la unificación de reservas repetidas y la persistencia transaccional. |
| `Viaje` (Método de Dominio) | `agregarOActualizarReserva(reserva)` | Regla de negocio pura: compara códigos PNR para unificar reservas repetidas sin duplicar. |
| Topic Kafka (Evento de Salida) | `TripUpdatedEvent` | Evento emitido al bus con payload JSON y clave `traveler_id` para actualizar el modelo de lectura. |

## Step 7: Análisis y Design Kanban

En este paso final revisamos el cumplimiento del objetivo de la iteración, actualizamos el tablero de progreso del diseño arquitectónico (*Design Kanban*) y dejamos fijado el hito del prototipo ejecutable (MVP).

---

### 1. Revisión del Objetivo y Alcance de la Iteración

* **¿Se cumplió el Iteration Goal?**
  **SÍ.** Se definieron con precisión las estructuras internas de software para los microservicios principales: el **Modelo de Dominio** con entidades ricas (encabezado por la clase `Viaje`), la arquitectura en capas (**Service Application**: Controller → Service → Repository) y las especificaciones formales de interfaz con **OpenAPI 3.0**.
* **Hito de la Iteración (Milestone MVP — Filmina 42):**
  **El diseño arquitectónico ya es suficiente para construir el prototipo ejecutable (MVP).** Con los controladores, las entidades de dominio y el diagrama de secuencia definidos, el equipo tiene todo lo necesario para implementar el camino vertical básico: recibir un correo/API simulado, consolidar el viaje en la base relacional, emitir el evento a Kafka y servir el itinerario consolidado a través del endpoint `GET /v1/viajes/{id}`.

---

### 2. Estado Actualizado del Design Kanban 

El tablero de seguimiento de requerimientos tras la Iteración 2 queda estructurado de la siguiente forma:

| Not Yet Addressed (Aún no abordados) | Partially Addressed (Parcialmente abordados) | Completely Addressed (Completamente abordados) |
|---|---|---|
| **UC2** (Filtrar remitentes seguros)<br>**UC3** (Gestión manual de reservas)<br>**UC5** (Archivado automático de viajes)<br>**UC6** (Integración con agencia preferida)<br>**UC7** (Compartir itinerario con designados)<br>**UC8** (Consultas pesadas de analítica)<br>**QA-7** (Seguridad en itinerarios compartidos)<br>**QA-8** (Interoperabilidad detallada con terceros)<br>**QA-9** (Evolucionabilidad: nuevos transportes)<br>**QA-10** (Despliegue multirregión fino)<br>**QA-11** (Integración con GPS móvil)<br>*Módulos avanzados (Recomendador / Chatbot)* | **QA-1** (Frescura < 5 min — modelado, falta prueba empírica)<br>**QA-2 / QA-3** (Latencia web/móvil — base documental definida)<br>**QA-4** (Disponibilidad 99,988 % — aislamiento listo, falta failover fino)<br>**QA-5** (Escalabilidad 15 M — particionado listo, falta dimensionar)<br>**QA-6** (Seguridad en correos — custodia aislada modelada)<br>**CRN-3** (Resiliencia ante lentitud de terceros)<br>**CRN-4** (Custodia y cifrado de datos personales)<br>**CRN-7** (Testing unitario e integración de repositorios)<br>**CRN-9** (Configuración de contenedores locales) | **CRN-1** (Establecer la estructura general del sistema)<br>**CRN-5** (Especificación formal de contratos OpenAPI)<br>**CRN-6** (Lógica de unificación de reservas repetidas)<br>**UC1** (Ingesta y escaneo de reservas por correo)<br>**UC4** (Visualización del viaje consolidado)<br>**UC9** (Ingesta de reservas externas vía API)<br>**CON-1** (Acceso multiplataforma: web y móvil)<br>**CON-2** (Uso de APIs estándar para integración)<br>**CON-4** (Operación global multirregión)<br>**CON-5** (Autorización explícita OAuth para correos) |

---

### 3. Nuevas Preocupaciones Detectadas (New Concerns)

* **CRN-10 (Estrategia de Caché y Replicación):** Para garantizar que el endpoint `GET /v1/viajes/{id}` devuelva el itinerario en menos de 800 ms bajo picos de carga masivos, se requiere diseñar la capa de caché en memoria de la base de lectura.
* **CRN-11 (Manejo de Errores y Reintentos en Kafka):** Políticas de reintento ante caídas transitorias de la base de datos de escritura (*Dead Letter Queues* / reintentos con retraso exponencial).

---

### 4. Próxima Iteración 

* **Objetivo de la Iteración 3:** Atender los atributos de calidad más exigentes: **Reliability, Availability y Scalability** (QA-4, QA-5 y QA-1), diseñando las tácticas de redundancia activa, tolerancia a fallas, escalado de contenedores y resiliencia de la infraestructura.