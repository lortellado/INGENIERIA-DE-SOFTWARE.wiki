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

### 2. Fundamento Metodológico (Roadmap Greenfield — Kazman Cap. 4 / Filmina 9)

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
    Al tratarse de la primera iteración de un sistema *greenfield*, todavía no existen componentes internos ni módulos definidos. 
  El punto de partida metodológico es la frontera exterior del sistema frente a sus actores externos.
  
    La técnica de **descomposición top-down** permite particionar esta caja negra en subsistemas de grano grueso orientados a     
  responsabilidades bien diferenciadas (*high cohesion*) y con acoplamiento débil (*loose coupling*), atendiendo las interacciones
  con cada actor del contexto:
  
    1. **Viajeros (Web y Móvil):** Clientes remotos que acceden a través de redes públicas no confiables.
    2. **Proveedores de Correo (Google, Microsoft, IMAP):** Extracción asíncrona y segura de reservas mediante OAuth y APIs de    
  correo.
    3. **Sistemas de Terceros (GDS, aerolíneas, hoteles, rentadoras):** Ingesta y sincronización de cambios a través de APIs      
  estándar externas.
    4. **Agencia de Viajes Preferida:** Integración de soporte y resolución de reclamos.
    5. **Redes Sociales:** Puntos de integración para compartir itinerarios.
    6. **Equipo de Datos (Analítica):** Consumidor masivo de eventos para analítica pesada y monetización.
  
    > El objetivo de la descomposición en esta iteración es definir los límites macro entre estos subsistemas para que la falla o 
  lentitud de uno jamás comprometa la disponibilidad del otro.