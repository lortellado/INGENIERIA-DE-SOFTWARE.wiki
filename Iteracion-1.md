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

En este paso adaptamos los conceptos de diseño a componentes de software con responsabilidades concretas, tecnologías estándar e interfaces preliminares de comunicación:

---

### 1. Componentes de Software y Asignación de Responsabilidades

#### A. Nivel de Clientes (Application Tier — Restricción CON-1)
* **Cliente Web (Rich Internet Application):** Aplicación que corre en el navegador del usuario. Carga una sola vez la interfaz y a partir de allí consulta datos al servidor sin recargar toda la página.
* **Cliente Móvil:** Aplicación para smartphones. Presenta el panel de viajes optimizado para pantallas pequeñas y consume directamente el sensor **GPS del dispositivo** para ubicar al viajero en el mapa de su itinerario (QA-11).
* *Ambos clientes se comunican exclusivamente con el sistema mediante peticiones web seguras (HTTPS).*

#### B. Nivel Perimetral y de Seguridad (API Tier — Táctica: Use an intermediary / Limit access)
* **API Gateway (El punto único de acceso):** Único intermediario expuesto a internet. Recibe las conexiones públicas con cifrado **TLS (HTTPS)**, verifica que el usuario esté autenticado mediante un token de sesión (**JWT**) y redirige el tráfico hacia la red privada donde corren los microservicios.
* **Servicio de Identidad y Autenticación (Identity Service):** Componente dedicado a gestionar las cuentas de usuario, verificar contraseñas y emitir los tokens de sesión digitales (JWT) que los clientes presentan en cada consulta.
* **Bóveda de Secretos (Secret Store — Táctica: Encrypt data / Limit access):** Almacén seguro con cifrado en disco (**AES**) para custodiar los permisos y tokens de acceso a las casillas de correo de los usuarios (QA-6, CRN-4). Ningún servicio general tiene acceso a esta bóveda.

#### C. Nivel de Servicios de Negocio (Product Services Tier — Contenedores en Red Privada)
* **Servicio de Ingesta de Correos (Email Ingestion Service):** Worker asíncrono. Lee las casillas de correo que el usuario autorizó explícitamente mediante OAuth (CON-5), detecta correos de reservas, extrae sus datos y publica eventos en el bus. Es el **único** componente con permisos para consultar la Bóveda de Secretos.
* **Servicio de Integración con Terceros (Provider Integration Service):** Actúa como adaptador (**Wrapper**) para conectarse con las APIs externas estándar de aerolíneas, hoteles y transportes (CON-2). Traduce los mensajes de los proveedores a un formato común y emite eventos en el bus.
* **Servicio de Viajes - Escritura (Trip Command Service):**  Fuente de verdad transaccional. Valida las reglas de negocio, consolida en los viajes las reservas automáticas detectadas por correo (UC1) o por APIs externas (UC9), unifica reservas repetidas para evitar duplicados,atiende la gestión manual de los usuarios (UC3) y archiva los viajes completados (UC5). Guarda los datos en la base relacional y emite avisos de cambios al bus.
* **Servicio de Viajes - Lectura (Trip Query Service — Táctica: Active redundancy):** Modelo de lectura optimizado para velocidad. Mantiene en memoria y en una base de lectura rápida los datos del itinerario para responder al panel web/móvil en menos de 800 ms (QA-2, QA-3). Corre con múltiples copias activas para que si una falla, otra responda de inmediato (QA-4).
* **Servicio de Ingesta Analítica (Analytics Ingestion Service):** Escucha los eventos del bus y los vuelca en un almacén de datos separado para que el equipo de datos haga análisis estadísticos y monetización sin afectar el panel de los usuarios (CRN-2).

#### D. Nivel de Comunicación Asíncrona (Táctica: Manage work requests)
* **Bus de Eventos (Event Bus — ej. Apache Kafka):** Canal central de mensajería asíncrona bajo el estilo *Publish-Subscribe*. Funciona como una cinta transportadora que desacopla a los servicios, ordenando los eventos por usuario (`traveler_id`) y actuando como colchón (cola) para absorber picos masivos de carga sin saturar a los receptores (QA-5).

#### E. Nivel de Datos (Data Tier — Persistencia Políglota)
* **Base de Datos de Escritura:** Motor relacional (SQL) para garantizar consistencia transaccional estricta (ACID) en la creación y modificación de viajes.
* **Base de Datos de Lectura:** Motor optimizado para consultas rápidas de lectura (clave-valor / documental), con los itinerarios ya armados y listos para servir.
* **Almacén Analítico:** Base de datos orientada a estadísticas masivas para el equipo de datos.

#### F. Despliegue e Infraestructura
* Todos los servicios se empaquetan en **contenedores (Docker)** para garantizar que corran de forma idéntica en cualquier servidor, distribuidos en múltiples centros de datos / zonas de disponibilidad (**Multi-AZ**) para tolerar caídas físicas de máquinas sin cortar el servicio (SLA 99,988 % de QA-4).

---

### 2. Relaciones de Comunicación e Interfaces Preliminares
* **Clientes → API Gateway:** Sincrónico vía HTTPS / REST con token de sesión en la cabecera.
* **API Gateway → Servicios internos:** Sincrónico por red privada protegida.
* **Servicios de Ingesta y Negocio entre sí:** Asincrónico mediante eventos (`ReservationDetected`, `TripUpdated`) a través del Bus de Eventos.
* **Servicio de Correo → Proveedores externos:** Conexión segura OAuth con permisos mínimos de lectura (CON-5).

> **Nota metodológica:** En esta etapa de la Iteración 1 todavía es temprano para definir interfaces en detalle (endpoints exactos o esquemas de campos); los contratos formales se especificarán en la Iteración 2 bajo el enfoque *Spec-driven*.

---

### 3. Nuevas Preocupaciones Arquitectónicas Detectadas (New Concerns)
Siguiendo la metodología ADD (Filmina 30), el diseño genera nuevos desafíos técnicos para el backlog:
* **CRN-5 (Definición de Contratos):** Necesidad de redactar contratos de interfaz formales (OpenAPI para REST y AsyncAPI para el bus de eventos) antes de construir el prototipo.
* **CRN-6 (Deduplicación y Consistencia Eventual):** Mecanismos para evitar registrar reservas duplicadas si un mismo viaje llega tanto por correo como por la API de la aerolínea.
* **CRN-7 (Observabilidad y Monitoreo):** Tácticas para auditar y monitorear los tiempos de procesamiento para verificar empíricamente que las actualizaciones demoren menos de 5 minutos (QA-1) y la disponibilidad se mantenga en 99,988 % (QA-4).

## Step 6: Sketch de vistas y registro de decisiones

En este paso documentamos preliminarmente la arquitectura mediante vistas de runtime (Componentes y Conectores) y formalizamos las decisiones tomadas usando Architecture Decision Records (ADRs) bajo el formato MADR.

---

### 1. Vista de Componentes y Conectores (C&C View — Runtime)

La vista C&C modela los elementos en tiempo de ejecución, sus vías de comunicación y los límites de la red privada para garantizar el aislamiento de fallas (QA-4) y la respuesta rápida en lecturas (QA-2/QA-3):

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
            QRY["Trip Query (Active Redundancy)"]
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
        DATA_TEAM["Equipo de Datos"]
    end

    WEB -->|"HTTPS + JWT"| GW
    MOB -->|"HTTPS + JWT"| GW
    GW -.->|"Valida token"| IDP

    GW -->|"Commands (REST)"| CMD
    GW -->|"Queries (REST)"| QRY

    EML <-->|"OAuth (Lectura)"| MAIL
    EML -->|"Lee tokens"| SEC
    PRV <-->|"APIs estándar"| EXT

    EML ==>|"ReservationDetected"| BUS
    PRV ==>|"ReservationDetected"| BUS
    CMD ==>|"TripUpdated"| BUS

    BUS ==>|"ReservationDetected"| CMD
    BUS ==>|"TripUpdated"| QRY
    BUS ==>|"TripUpdated"| ANA

    CMD --> WDB
    QRY --> RDB
    ANA --> DW
    DATA_TEAM --> DW
```
#### Leyenda de la Vista C&C:

* **Elementos:** Nodos organizados por capas de arquitectura.
* **Línea simple (`-->`):** Conector síncrono Request-Response (HTTPS / REST).
* **Línea gruesa (`==>`):** Conector asíncrono Publish-Subscribe a través del Event Bus.
* **Línea punteada (`-.->`):** Validación de token de seguridad.

#### Flujos de Ejecución Principales:

* **Read Path (Camino de Lectura — QA-2 / QA-3):**
  Cliente → API Gateway (valida token con IdP) → Trip Query → Read DB / Cache.
  Es directo y de altísima velocidad (< 800 ms), totalmente desacoplado de la ingesta.
* **Write Path (Camino de Ingesta Asíncrona — QA-1 / QA-4):**
  Email / API Externa → Ingestion Service ⇒ Event Bus ⇒ Trip Command → Command DB ⇒ Event Bus ⇒ Trip Query (actualiza Read DB) y Analytics Ingestion (actualiza DW).
  Si la base de escritura o un conector externo se satura, el broker retiene los mensajes y el panel de lectura sigue respondiendo sin interrupciones.

---

### 2. Tabla de Asignación de Responsabilidades 

| Elemento | Responsabilidad Principal | Táctica / Justificación Arquitectónica |
| :--- | :--- | :--- |
| **Front-End Web / Móvil** | Presentación del panel centrado en el viaje, interacción con GPS móvil y almacenamiento local de token. | Separation of concerns (CON-1, QA-11). |
| **API Gateway** | Único punto de entrada perimetral: terminación TLS, validación de JWT, balanceo y limitación de tasa (rate limit). | Tácticas: Use an intermediary, Limit access (Seguridad y Modificabilidad). |
| **Identity Provider** | Autenticación de usuarios, registro y firma criptográfica de tokens JWT. | Táctica: Authenticate actors (Seguridad). |
| **Secret Store** | Almacenamiento seguro y aislado de credenciales y tokens OAuth de casillas de correo. | Tácticas: Encrypt data, Limit access (QA-6, CRN-4). |
| **Email Ingestion Service** | Sondeo y lectura autorizada de correos, extracción de datos de reservas y publicación de eventos. | Alta cohesión; es el único servicio con acceso al Secret Store. |
| **Provider Integration Service** | Adaptador hacia APIs de aerolíneas y hoteles; normalización de formatos heterogéneos. | Táctica: Tailor interface (Wrapper) (CON-2, QA-8). |
| **Trip Command Service** | Lógica de negocio transaccional: consolidación de viajes, deduplicación de reservas y archivado. | Fuente de verdad del dominio; transacciones ACID locales. |
| **Trip Query Service** | Servicio de consulta desnormalizado para responder lecturas masivas del dashboard en < 800 ms. | Tácticas: Active redundancy, Maintain multiple copies of data (QA-2, QA-4). |
| **Analytics Ingestion Service** | Transformación y volcado de eventos de viaje hacia el almacén analítico. | Táctica: Manage resources (Aislar analítica de transacciones - CRN-2). |
| **Event Bus (Apache Kafka)** | Colchón asíncrono para absorción de picos y desacoplamiento temporal de eventos. | Táctica: Manage work requests (Escalabilidad QA-5 y Resiliencia CRN-3). |

> **Por qué importa:** Cada elemento tiene una responsabilidad única y bien delimitada (High Cohesion), desacoplada de los demás (Low Coupling), lo que evita la deuda técnica y garantiza que una falla en la ingesta jamás tumbe el panel de lectura.

### 3. Decisiones Registradas (ADRs)

| ADR | Título | Decisión del Step 4 |
|---|---|---|
| [ADR-001](ADRs-IT1#adr-001) | Descomposición en microservicios | Microservicios independientes |
| [ADR-002](ADRs-IT1#adr-002) | Separación de lectura y escritura (CQRS) | CQRS |
| [ADR-003](ADRs-IT1#adr-003) | Bus de eventos publish-subscribe (Kafka) | Event Bus |
| [ADR-004](ADRs-IT1#adr-004) | API Gateway como único punto de entrada | API Gateway |
| [ADR-005](ADRs-IT1#adr-005) | Identity Provider con tokens JWT | API Gateway / Identity |
| [ADR-006](ADRs-IT1#adr-006) | Bóveda de secretos y OAuth para correos | Custodia de tokens |
| [ADR-007](ADRs-IT1#adr-007) | Pipeline analítico desacoplado | Pipeline analítico |
| [ADR-008](ADRs-IT1#adr-008) | Redundancia activa multi-AZ | Redundancia activa |
| [ADR-009](ADRs-IT1#adr-009) | Monitoreo de salud de instancias | Heartbeat |

---

## Step 7: Análisis y Design Kanban

En este paso final de la iteración revisamos críticamente si se cumplió el objetivo propuesto, actualizamos el estado de los requerimientos en el tablero *Design Kanban* e identificamos nuevos desafíos técnicos que alimentarán las próximas iteraciones.

---

### 1. Revisión del Objetivo y Propósito del Diseño

* **¿Se cumplió el Iteration Goal (CRN-1)?**
  **SÍ.** Se definió la macro-estructura del sistema mediante una arquitectura heterogénea (Multi-tier en presentación, microservicios en lógica de negocio y bus de eventos para ingesta). Se establecieron los límites de los subsistemas, las responsabilidades de cada componente y los mecanismos de comunicación en la vista C&C.

* **¿Se cumplió el Design Purpose?**
  **SÍ.** Quedaron fijadas las bases estructurales más costosas de cambiar, aislando los caminos críticos para proteger la disponibilidad (QA-4), la escalabilidad (QA-5) y la seguridad de las credenciales (QA-6).

* **¿Se verificaron las medidas de respuesta numéricas?**
  **No todavía.** En la Iteración 1 se definieron las estructuras para hacerlas posibles (por ejemplo, separar lectura de escritura). La verificación empírica de latencias exactas (< 800 ms) y tolerancia a fallas se aborda con tácticas finas en las iteraciones siguientes y en las pruebas del prototipo.

---

### 2. Estado del Design Kanban

El progreso del backlog tras la Iteración 1 queda reflejado en las tres columnas:

| Not Yet Addressed (Aún no abordados) | Partially Addressed (Parcialmente abordados) | Completely Addressed (Completamente abordados) |
|---|---|---|
| **UC2** (Filtrar remitentes)<br>**UC3** (Gestión manual)<br>**UC5** (Archivar viajes)<br>**UC6** (Agencia preferida)<br>**UC7** (Compartir itinerario)<br>**UC8** (Consultas de analítica)<br>**QA-2** (Latencia web < 800 ms)<br>**QA-3** (Latencia móvil < 1,4 s)<br>**QA-7** (Seguridad itinerarios)<br>**QA-8** (Interoperabilidad APIs)<br>**QA-9** (Nuevos transportes)<br>**QA-10** (Multirregión fino)<br>**QA-11** (Usabilidad GPS)<br>**CON-4** (Operación global multirregión)<br>*Módulo avanzado (2da entrega)* | **UC1** (Ingesta correos - estructura macro)<br>**UC4** (Visualizar viajes - modelo lectura)<br>**UC9** (Ingesta APIs - wrapper macro)<br>**QA-1** (Frescura < 5 min - bus asíncrono)<br>**QA-4** (Disponibilidad 99,988 % - aislamiento fallas)<br>**QA-5** (Escalabilidad 15M - desacople elástico)<br>**QA-6** (Seguridad correos - secret store)<br>**CRN-2** (Aislar analítica - pipeline separado)<br>**CRN-3** (Resiliencia terceros - buffer eventos)<br>**CRN-4** (Custodia de datos - cifrado)<br>**CON-3** (Interoperabilidad con correo - Email Ingestion) |**CRN-1** (Establecer la estructura general del sistema)<br>**CON-1** (Acceso web y móvil)<br>**CON-2** (Uso de APIs estándar)<br>**CON-5**(Autorización explícita OAuth) |

---

### 3. Nuevas Preocupaciones Arquitectónicas Generadas (New Concerns)

Siguiendo el principio de ADD de que *"el diseño genera nuevos requerimientos"*, se incorporan al backlog:

* **CRN-5 (Definición formal de contratos - Spec-driven):** Necesidad de especificar formalmente los contratos de endpoints (OpenAPI 3.0) y de eventos (AsyncAPI) antes de codificar.
* **CRN-6 (Deduplicación e Idempotencia):** Reglas para evitar registrar reservas duplicadas si un mismo vuelo llega en simultáneo por correo y por la API de la aerolínea.
* **CRN-7 (Observabilidad y Trazabilidad):** Monitoreo distribuido para medir la cota de 5 minutos (QA-1) y auditar el tiempo de actividad mensual (QA-4).

---

### 4. Próxima Iteración (Hacia la Iteración 2)

* **Objetivo de la Iteración 2:** Diseñar las estructuras internas que soportan la **Primary Functionality** (UC1, UC4 y UC9): descomposición interna de los servicios, modelo de dominio y definición de interfaces y contratos formales.