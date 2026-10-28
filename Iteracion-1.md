## Step 1: Review inputs

### 1. Contexto Metodológico

* **Contexto:** Greenfield en dominio maduro (siguiendo el roadmap de Cervantes & Kazman, Cap. 4).
* **Propósito del Diseño (Design Purpose):** Diseñar la arquitectura base del sistema "Trotamundos" y sentar los cimientos técnicos para un prototipo ejecutable bajo el enfoque *Spec-driven development* que demuestre su viabilidad técnica.

---

### 2. Tabla Resumen de Entradas al Backlog

| Categoría | Detalle |
|---|---|
| **Design Purpose** | Greenfield: decisiones para construir la arquitectura macro y el prototipo ejecutable |
| **Primary Functionality** | UC1, UC4, UC9 (identificados como críticos en el análisis inicial) |
| **Secondary Functionality** | UC2, UC3, UC5, UC6, UC7, UC8 |
| **QA Scenarios (Primary Drivers)** | QA-1 (H, H), QA-4 (H, H), QA-5 (H, H), QA-6 (H, H) |
| **QA Scenarios (Secondary Drivers)** | QA-2 (H, M), QA-3 (H, M), QA-7 (H, M), QA-8 (H, M), QA-9 (H, M), QA-10 (M, H), QA-11 (M, L) |
| **Constraints** | Todas: CON-1, CON-2, CON-3, CON-4, CON-5 |
| **Concerns** | Todas: CRN-1, CRN-2, CRN-3, CRN-4 |

---

### 3. Detalle de los Requerimientos del Sistema

#### Funcionalidad (Casos de Uso)

* **UC1 - Sondear y escanear correos:** Detección automática de reservas en casillas personales de usuarios.
* **UC2 - Filtrar remitentes:** Gestión de listas de remitentes seguros (whitelists).
* **UC3 - Gestión manual de reservas:** Alta, modificación y baja manual de reservas en el panel.
* **UC4 - Visualizar reservas agrupadas por viaje:** Presentación unificada del itinerario centrado en el viaje.
* **UC5 - Archivar viajes completados:** Limpieza y archivado automático del panel tras finalizar el viaje.
* **UC6 - Integración con agencia preferida:** Soporte y resolución rápida de problemas mediante agencia.
* **UC7 - Compartir itinerarios:** Compartir viajes exclusivamente con personas designadas.
* **UC8 - Consultar analíticas de viajes:** Consultas analíticas complejas por parte del equipo de datos.
* **UC9 - Integración con terceros por API:** Obtención de detalles, cambios y cancelaciones desde aerolíneas, hoteles y transportes.

#### Atributos de Calidad (Utility Tree)

* **QA-1 [Rendimiento] (H, H):** Actualizaciones externas reflejadas en la app en < 5 minutos.
* **QA-2 [Rendimiento] (H, M):** Latencia de respuesta del panel web ≤ 800 ms.
* **QA-3 [Rendimiento] (H, M):** Primer despliegue de contenido móvil (FCP) < 1,4 s.
* **QA-4 [Disponibilidad] (H, H):** Uptime con máximo de 5 minutos/mes de inactividad no planificada (≈ 99,988 %).
* **QA-5 [Escalabilidad] (H, H):** 15 M de cuentas, 2 M WAU y picos de 5× ante disrupciones climáticas.
* **QA-6 [Seguridad] (H, H):** 100 % de accesos no autorizados a correos rechazados; 0 credenciales expuestas.
* **QA-7 [Seguridad] (H, M):** 100 % de accesos no autorizados a itinerarios compartidos rechazados.
* **QA-8 [Interoperabilidad] (H, M):** 100 % de mensajes válidos de APIs estándar procesados correctamente.
* **QA-9 [Evolucionabilidad] (H, M):** Incorporación de nuevos medios de transporte sin afectar los existentes.
* **QA-10 [Internacionalización] (M, H):** Operación multirregión manteniendo latencias locales.
* **QA-11 [Usabilidad] (M, L):** Interacción con el GPS del dispositivo móvil en el contexto del viaje.

#### Restricciones (Constraints)

* **CON-1:** Interfaz centrada en el viaje, accesible vía web y dispositivo móvil.
* **CON-2:** Uso de APIs estándar para integrarse con sistemas de terceros.
* **CON-3:** Interoperabilidad con proveedores de correo y redes sociales.
* **CON-4:** Operación global multirregión.
* **CON-5:** El acceso al correo de los usuarios requiere su autorización explícita.

#### Preocupaciones Arquitectónicas (Architectural Concerns)

* **CRN-1:** Establecer la estructura general del sistema.
* **CRN-2:** Aislar consultas analíticas pesadas de la operación del panel.
* **CRN-3:** Resiliencia ante fallas y latencia de APIs externas.
* **CRN-4:** Protección y custodia de datos personales y credenciales de acceso.

---

### 4. Estado del Design Backlog

El 100 % de los elementos anteriores ingresa al *design backlog* en la columna **Not Yet Addressed**.

## Step 2: Iteration goal

### 1. Definición del Goal

* **Iteration Goal:** **CRN-1 — Establecer la estructura general del sistema.**

---

### 2. Fundamento Metodológico

En sistemas *greenfield* dentro de un dominio maduro, el método ADD prescribe que la primera iteración no debe intentar resolver casos de uso específicos ni implementar lógica de negocio, sino **definir el esqueleto arquitectónico macro** (Reference Architecture + Deployment Patterns).

Siguiendo el principio *"let risk be your guide"*, se deben tomar primero las decisiones estructurales más difíciles y costosas de revertir: el estilo del back-end, la forma en que se comunican los componentes y el aislamiento de fallas para proteger los atributos de calidad más críticos.

---

### 3. Drivers Seleccionados para Guiar la Estructura (Drivers a tener presentes)

A partir del backlog cargado en el Step 1, se seleccionan los drivers que imponen fuerzas directas sobre la macro-estructura:

| Driver | Tipo | Fuerza Arquitectónica sobre la Estructura General |
|---|---|---|
| **CRN-1** | Concern | **Driver guía:** Exige definir los límites del sistema, sus subsistemas principales y las vías de comunicación macro. |
| **QA-4** (Disponibilidad ≤ 5 min/mes) | QA (H, H) | **99,988 % de uptime:** Descarta arquitecturas con puntos únicos de falla. Obliga a que los subsistemas fallen de manera aislada (evitar efecto cascada). |
| **QA-5** (Escalabilidad 15M / picos 5×) | QA (H, H) | Exige que los componentes de ingesta masiva y los de consulta rápida puedan escalar horizontalmente de forma independiente. |
| **QA-1** (Frescura < 5 min) | QA (H, H) | Exige un modelo de comunicación asíncrono basado en eventos; el sondeo o ingesta no puede ser sincrónico bloqueante. |
| **QA-6** / **CRN-4** (Seguridad y tokens de correo) | QA (H, H) / Concern | Exige aislar físicamente el almacenamiento y procesamiento de tokens OAuth en un componente restringido, fuera del acceso general. |
| **CRN-2** (Aislar analítica pesada) | Concern | Exige desacoplar el camino de ingesta analítica del camino transaccional para que las consultas pesadas del equipo de datos no consuman recursos del panel de usuarios. |
| **CRN-3** (Resiliencia ante terceros) | Concern | Exige un intermediario asíncrono (broker) para absorber latencias o caídas de APIs de aerolíneas, hoteles y proveedores de correo. |
| **CON-1** a **CON-5** | Constraints | **Todas presentes:** Acceso web/móvil (**CON-1**), APIs estándar (**CON-2**), interoperabilidad (**CON-3**), preparación multirregión (**CON-4**) y autorización explícita OAuth (**CON-5**). |

> **Criterio rector de la iteración:** Seguridad perimetral, alta disponibilidad y desacoplamiento asíncrono desde el primer día.

---

### 4. Drivers Diferidos (Alcance Fuera de esta Iteración)

Siguiendo la disciplina estricta de ADD, se explicita qué requerimientos del backlog **NO** se atienden en esta iteración y en qué momento se abordarán:

* **Diferidos a la Iteración 2 (Primary Functionality):**
  * Descomposición interna de la lógica de negocio y modelo de dominio de **UC1**, **UC4** y **UC9**.
  * Tácticas finas de latencia para el panel web (**QA-2**) y móvil (**QA-3**).
  * Definición de contratos e interfaces para APIs de terceros (**QA-8**).
  * Reference architecture detallada para el cliente (**CON-1**).
* **Diferidos a Iteraciones 3 y 4 (QAs secundarios, tácticas y operabilidad):**
  * Control de acceso y tokens para compartir itinerarios (**QA-7**).
  * Extensibilidad y contratos para nuevos transportes (**QA-9**).
  * Despliegue y particionamiento multirregión fino (**QA-10**).
  * Integración móvil con GPS (**QA-11**).
  * Funcionalidad secundaria: whitelists (**UC2**), edición manual (**UC3**), archivado automático (**UC5**), integración con agencia preferida (**UC6**).
* **Segunda Entrega:**
  * Requerimientos funcionales avanzados (Módulo de Recomendación con human-in-the-loop o Asistente Virtual / Chatbot).

## Step 3: Elementos a refinar

### 1. Elemento Seleccionado

* **Elemento a refinar:** El sistema **Trotamundos completo** (visto como la caja negra delimitada en el Diagrama de Contexto).

---

### 2. Tipo de Refinamiento

* **Tipo:** **Descomposición (*Decomposition* top-down).**

---

### 3. Justificación Metodológica 

Al tratarse de la primera iteración de un sistema *greenfield*, todavía no existen componentes internos ni módulos definidos. El punto de partida metodológico es la frontera exterior del sistema frente a sus actores externos.

La técnica de **descomposición top-down** permite particionar esta caja negra en subsistemas de grano grueso orientados a responsabilidades bien diferenciadas (*high cohesion*) y con acoplamiento débil (*loose coupling*), atendiendo las interacciones con cada actor del contexto:

1. **Viajeros (Web y Móvil):** Clientes remotos que acceden a través de redes públicas no confiables.
2. **Proveedores de Correo (Google, Microsoft, IMAP):** Extracción asíncrona y segura de reservas mediante OAuth y APIs de correo.
3. **Sistemas de Terceros (GDS, aerolíneas, hoteles, rentadoras):** Ingesta y sincronización de cambios a través de APIs estándar externas.
4. **Agencia de Viajes Preferida:** Integración de soporte y resolución de reclamos.
5. **Redes Sociales:** Puntos de integración para compartir itinerarios.
6. **Equipo de Datos (Analítica):** Consumidor masivo de eventos para analítica pesada y monetización.

> El objetivo de la descomposición en esta iteración es definir los límites macro entre estos subsistemas para que la falla o lentitud de uno jamás comprometa la disponibilidad del otro.

## Step 4: Design concepts y alternativas descartadas

### 1. Estilo Arquitectónico Macro: Arquitectura Heterogénea Jerárquica

Los sistemas reales complejos no adoptan un estilo puro aislado, sino una **combinación heterogénea** estructurada jerárquicamente para atender distintos atributos de calidad:

1. **Perímetro y Presentación (Estilo Multi-tier / Client-Server):** Clientes RIA web y móvil en el *Application Tier* que se comunican de forma síncrona mediante HTTPS con un **API Gateway** en el *API Tier*.
2. **Lógica de Negocio (Estilo Service-Oriented Architecture / Microservicios):** En el *Product Services Tier*, los servicios se descomponen por responsabilidad de negocio con alta cohesión y despliegue independiente.
3. **Comunicación Asíncrona e Ingesta (Estilo Publish-Subscribe / Event Bus):** Canal desacoplado de eventos para la ingesta de correos, actualizaciones de terceros y replicación hacia el pipeline analítico.

---

### 2. Tabla de Decisiones de Diseño y Tácticas Aplicadas

| Decisión de Diseño | Estilo / Táctica | Rationale Arquitectónico | Drivers Satisfechos |
|---|---|---|---|
| **Separación de Ingesta/Escritura y Consulta (CQRS)** | Pattern + Táctica Performance: *Maintain multiple copies of data* | Separa el camino transaccional de escritura (ingesta pesada de correos y APIs) del camino de consulta del dashboard. La escritura valida el modelo de dominio; las lecturas consultan un modelo desnormalizado y optimizado para responder en < 800 ms. | QA-1, QA-2, QA-3, QA-4 |
| **Descomposición en Microservicios Independientes** | Estilo: *Service-Oriented Architecture* + Táctica Modificabilidad: *Encapsulate* / *Split module* | **Aislamiento de fallas (Blast Radius Control):** Si el conector de una aerolínea o el procesador de correos colapsa por una disrupción masiva, el servicio de consultas de viajes sigue 100 % operativo, protegiendo el uptime de 99,988 %. Permite además el escalado elástico independiente de los workers. | QA-4, QA-5, CRN-3 |
| **Intermediario Asíncrono de Eventos (Event Bus)** | Estilo: *Publish-Subscribe* + Táctica Performance: *Manage work requests* | Los eventos de reservas (`ReservationDetected`, `TripUpdated`) se publican en un bus distribuido. El broker desacopla a los emisores de los receptores, absorbe los picos de carga como buffer (cola persistente) y permite reintentos asíncronos sin bloquear a los clientes. | QA-1, QA-5, CRN-3 |
| **Punto Único de Entrada Perimetral (API Gateway)** | Tácticas Modificabilidad / Seguridad: *Use an intermediary*, *Limit access*, *Limit exposure* | Punto de entrada único para el tráfico público. Centraliza terminación TLS, balanceo de carga, limitación de tasa (rate limiting) y validación de tokens de sesión, aislando los microservicios en una subred privada. | QA-6, CRN-4, CON-1 |
| **Pipeline Analítico Desacoplado** | Estilo: *Publish-Subscribe* + Táctica Performance: *Resource scheduling* / *Manage resources* | Los eventos de viaje se replican hacia un almacén analítico dedicado (Data Warehouse/Lake). El equipo de datos ejecuta consultas analíticas pesadas sin competir por memoria, CPU o bloqueos de base de datos con el panel transaccional. | CRN-2, QA-5 |
| **Redundancia Activa en Servicios de Consulta** | Táctica Disponibilidad: *Active redundancy* (Hot Spare) | El servicio de lectura se despliega con múltiples instancias activas detrás de balanceadores en múltiples zonas de disponibilidad (Multi-AZ) con failover inmediato. | QA-4 (≤ 5 min/mes) |
| **Monitoreo de Salud de Instancias** | Táctica Disponibilidad: *Fault detection (Heartbeat / Ping-Echo)* | El API Gateway y el orquestador verifican continuamente la salud de los servicios para retirar inmediatamente del enrutamiento a cualquier nodo degradado (*Removal from service*). | QA-4 |
| **Custodia Segregada de Tokens de Correo** | Tácticas Seguridad: *Authenticate actors*, *Authorize actors*, *Limit access*, *Encrypt data* | Consentimiento explícito vía OAuth 2.0 con permisos mínimos (CON-5). Los tokens de acceso se almacenan cifrados (AES-256) en un *secret store* dedicado, accesible única y exclusivamente por el servicio de ingesta de correos. | QA-6, CRN-4, CON-5 |

---

### 3. Alternativas Descartadas y Justificación Técnica (Trade-offs)

#### 1. Back-end Monolítico Tradicional

* **Pros:** Simplicidad inicial de desarrollo y despliegue; transacciones ACID locales directas en una única base de datos.
* **Por qué se descarta:**
  1. **Disponibilidad (QA-4):** Presenta un punto único de falla (SPOF) crítico. Si el worker de parseo de correos sufre un bloqueo de memoria o una dependencia de terceros cuelga el pool de conexiones, cae la aplicación entera, violando el estricto SLA de 5 min/mes de inactividad.
  2. **Escalabilidad (QA-5):** Obliga a escalar todo el monolito para atender un pico temporal de procesamiento de correos o eventos climáticos.
  3. **Aislamiento analítico (CRN-2):** Las consultas pesadas del equipo de datos competirían por recursos con las consultas de los usuarios.

#### 2. Monolito Modular

* **Pros:** Excelente cohesión lógica a nivel de código y menor sobrecarga operativa que un sistema distribuido.
* **Por qué se descarta:** Aunque establece límites lógicos entre módulos, **comparte el mismo proceso de ejecución y memoria en runtime**. Una falla no capturada o saturación de CPU en la integración con aerolíneas degrada o tumba el dashboard de lectura de los viajeros. No ofrece tolerancia a fallas física ni escalado independiente de infraestructura.

#### 3. Comunicación Síncrona Request-Response interna (REST/gRPC punto a punto)

* **Pros:** Modelo mental simple y familiar; confirmación síncrona punto a punto.
* **Por qué se descarta:** Genera acoplamiento temporal estricto y efecto cascada de fallas (*cascading failures*). Si un proveedor externo tarda 4 segundos en responder, agota los hilos de los servicios aguas arriba. El estilo *Publish-Subscribe* (Event Bus) desacopla la comunicación y garantiza que los eventos se procesen asíncronamente respetando la cota de 5 minutos (QA-1).

#### 4. Base de Datos Única Compartida (Shared Data / Repository)

* **Pros:** Permite *joins* directos y evita la necesidad de sincronizar réplicas de datos.
* **Por qué se descarta:** Constituye un cuello de botella de concurrencia e I/O masivo. Impide optimizar esquemas diferenciados (escritura normalizada vs. lectura desnormalizada en memoria) y expone datos sensibles de credenciales a consultas generales.

---

### 4. Costo Explícito y Riesgos Asumidos

>  **Consistencia Eventual:** La combinación de Microservicios con Publish-Subscribe (CQRS) implica que el modelo de lectura no se actualiza instantáneamente en la misma transacción física que la ingesta. Este compromiso es aceptable y seguro porque el driver de rendimiento tolera hasta 5 minutos de frescura (QA-1), mientras que la disponibilidad (QA-4) y la absorción de picos (QA-5) son innegociables.

## Step 5: Instanciación

En este paso se bajan los conceptos abstractos a decisiones tecnológicas concretas, asignando responsabilidades específicas y estableciendo los mecanismos de comunicación e interfaces preliminares:

### 1. Componentes de Software e Instanciación Tecnológica

1. **Clientes de Presentación (Application Tier — CON-1):**
   * **Web Client (RIA):** SPA desarrollada en **React / Angular**, servida estáticamente mediante una CDN global con almacenamiento en caché (táctica: *Maintain multiple copies of data*).
   * **Mobile Client:** Aplicación móvil híbrida/nativa (**React Native / Flutter**) que interactúa directamente con APIs nativas del dispositivo móvil para geolocalización por GPS (QA-11) y almacenamiento local seguro de tokens de sesión.

2. **Perímetro de Entrada (API Tier — Táctica: *Use an intermediary / Limit access*):**
   * **API Gateway gestionado (ej. Kong / AWS API Gateway):** Punto único de entrada perimetral con terminación TLS 1.3. Se encarga del enrutamiento de peticiones, balanceo de carga, limitación de tasa (*rate limiting*) y validación de tokens de sesión (JWT) antes de reenviar el tráfico a la red privada.

3. **Gestión de Identidad y Seguridad (Táctica: *Authenticate actors, Limit exposure*):**
   * **Identity Provider gestionado (IdP - ej. Keycloak / AWS Cognito / Auth0):** Administra el ciclo de vida de usuarios, credenciales y emisión de tokens firmados (JWT) con scopes de autorización.
   * **Secret Store Cifrado (ej. HashiCorp Vault / AWS Secrets Manager):** Bóveda dedicada para la custodia segura de *refresh tokens* y credenciales de acceso a casillas de correo personales (QA-6, CRN-4). El acceso está restringido por políticas IAM estrictas y los datos se cifran en reposo mediante AES-256.

4. **Servicios de Negocio (Product Services Tier — Microservicios en Contenedores):**
   * **Email Ingestion Service (Worker asíncrono - Command Side):** Responsable exclusivo de interactuar con proveedores de correo (Gmail API, Microsoft Graph vía OAuth 2.0). Sondea o recibe webhooks, extrae reservas de los correos y publica eventos. Es el **único** componente con permisos para consultar el *Secret Store*.
   * **Provider Integration Service (Adapter/Wrapper - Command Side):** Servicio que implementa la táctica *Tailor interface (Wrapper)* para interactuar mediante APIs estándar con aerolíneas, hoteles y rentadoras (CON-2). Normaliza mensajes heterogéneos y emite eventos de actualización externa.
   * **Trip Management Service (Command Side):** Fuente de verdad transaccional para la consolidación de viajes. Resuelve la deduplicación de reservas, la agrupación de reservas por viaje, la carga manual (UC3) y el archivado automático (UC5). Persiste en la base de datos de escritura y publica eventos de cambio.
   * **Trip Query Service (Read Side — Táctica: *Active redundancy*):** Servicio optimizado exclusivamente para lecturas masivas del dashboard. Consume eventos para actualizar vistas materializadas en memoria y responde consultas de usuarios en < 800 ms (QA-2/QA-3). Se despliega con múltiples réplicas activas detrás de balanceadores.
   * **Analytics Ingestion Service:** Servicio desacoplado que consume eventos del bus y los transforma para alimentar el almacén analítico, aislando las consultas pesadas del equipo de datos (CRN-2).

5. **Backbone de Comunicación y Eventos (Táctica: *Manage work requests*):**
   * **Apache Kafka (Event Bus distribuido):** Actúa como registro inmutable de eventos (*distributed commit log*). Los tópicos clave (`ReservationDetected`, `TripUpdated`) utilizan particionamiento por `traveler_id` para garantizar orden estricto de eventos por usuario y permiten *log compaction* para reconstrucción de estado.

6. **Persistencia Políglota (Data Tier):**
   * **Command Database (DB de Escritura):** Base de datos relacional (**PostgreSQL**) con soporte transaccional ACID estricto para garantizar consistencia en la creación y consolidación de itinerarios.
   * **Read Database (DB de Lectura):** Base de datos documental / clave-valor (**MongoDB / Redis**) desnormalizada por viaje y usuario, optimizada para lecturas de baja latencia con réplicas de lectura.
   * **Analytical Store (Almacén de Datos):** Base de datos analítica columnar (**ClickHouse / Snowflake**) para consultas masivas de monetización del equipo de datos (CRN-2).

7. **Infraestructura y Despliegue:**
   * Contenedores **Docker** orquestados mediante **Kubernetes** en subredes privadas (VPC) desplegados en múltiples zonas de disponibilidad (**Multi-AZ**) para garantizar el SLA de uptime del 99,988 % (QA-4).

---

### 2. Relaciones de Comunicación e Interfaces Preliminares
* **Clientes → API Gateway:** Sincrónico vía **HTTPS / REST + JSON**. Tokens JWT en el header `Authorization: Bearer <token>`.
* **API Gateway → Microservicios:** Sincrónico vía **REST / HTTP privado** o **gRPC** de alto rendimiento dentro de la red interna.
* **Microservicios entre sí (Command → Query / Analítica):** Asincrónico desacoplado mediante eventos serializados en **JSON / Avro / Protobuf** sobre topics de **Apache Kafka**.
* **Email Ingestion → Proveedores de Correo:** Sincrónico/Asíncrono vía **OAuth 2.0 + REST APIs (Google/Microsoft)** y webhooks push.
* **Provider Integration → Aerolíneas/Hoteles:** Sincrónico vía **APIs estándar REST / SOAP** de los proveedores.

---

### 3. Nuevas Preocupaciones Arquitectónicas Generadas (New Concerns)
Siguiendo la metodología ADD (Filmina 30), las decisiones de instanciación revelan nuevos desafíos técnicos que entran al backlog:
* **CRN-5 (Consistencia eventual e idempotencia):** Mecanismos para procesar eventos duplicados (at-least-once delivery) y deduplicar reservas que lleguen simultáneamente por correo y por API externa.
* **CRN-6 (Spec-driven contracts):** Formalización de especificaciones de contratos antes de la implementación: OpenAPI 3.0 para REST y AsyncAPI para eventos de Kafka.
* **CRN-7 (Observabilidad y trazabilidad distribuida):** Necesidad de correlacionar trazas (*Distributed Tracing* con OpenTelemetry) para auditar y verificar que las actualizaciones externas impacten en < 5 minutos (QA-1) y monitorear el SLA de disponibilidad (QA-4).