# Iteración 5 — Módulo avanzado: Asistente Virtual (2ª entrega)

> **Nota:** esta iteración corresponde a la segunda entrega y **no modifica** las Iteraciones 1 a 4 ni sus ADRs (ADR-001 a ADR-030). Cuando una decisión nueva afecta a una anterior, se resuelve con un ADR nuevo que la extiende, sin editar el original.

## Step 1: Review inputs

### 1. Contexto Metodológico

- **Contexto:** extensión de un diseño ya existente (Iteraciones 1 a 4) con un módulo nuevo, el asistente virtual.
- **Propósito del Diseño (Design Purpose):** diseñar la incorporación del asistente virtual a la arquitectura existente, reutilizando sus capacidades sin modificarlas.

---

### 2. Tabla Resumen de Entradas al Backlog

| Categoría | Detalle |
|---|---|
| **Design Purpose** | Extender la arquitectura con el asistente virtual y un prototipo funcional |
| **Primary Functionality** | UC10, UC11, UC13 |
| **Secondary Functionality** | UC12 |
| **QA Scenarios (Primary Drivers)** | QA-13 (H, H), QA-14 (H, M), QA-17 (H, M) |
| **QA Scenarios (Secondary Drivers)** | QA-12 (M, M), QA-15 (M, M), QA-16 (M, M) |
| **Constraints** | Nueva: CON-6. Vigentes que afectan al asistente: CON-1, CON-4 |
| **Concerns** | Nuevas: CRN-16, CRN-17. Vigente relacionada: CRN-4 |

---

### 3. Detalle de los Requerimientos de la Iteración

Los casos de uso, los escenarios y las preocupaciones están definidos en las páginas de análisis inicial, en sus secciones "Ampliación 2ª entrega":

- Casos de uso: [Requerimientos Funcionales](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Requerimientos-Funcionales) (UC10 a UC13).
- Escenarios de calidad: [Atributos de Calidad](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Atributos-de-Calidad) (QA-12 a QA-17) y su priorización en el [Utility Tree](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Utility-Tree).
- Restricciones y preocupaciones: [Restricciones y Concerns](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Restricciones-y-Concerns) (CON-6, CRN-16, CRN-17).

#### Resumen de los drivers

| ID | Driver | Prioridad |
|---|---|---|
| UC10 | Consultar el estado de un viaje conversando | Alta (primario) |
| UC11 | Reprogramar o modificar un viaje conversando | Alta (primario) |
| UC12 | Resolver un problema menor | Media (secundario) |
| UC13 | Derivar un caso complejo a la agencia | Alta (primario) |
| QA-13 | Seguridad: acceso a datos del usuario | (H, H) |
| QA-14 | Seguridad: acciones con confirmación | (H, M) |
| QA-17 | Escalabilidad del asistente | (H, M) |
| QA-12 | Rendimiento del asistente | (M, M) |
| QA-15 | Disponibilidad ante falla del motor de lenguaje | (M, M) |
| QA-16 | Modificabilidad (motor y capacidades) | (M, M) |
| CON-6 | Se delegan a la agencia solo los casos complejos | Restricción |
| CRN-16 | Usar las capacidades existentes respetando los permisos del usuario | Concern |
| CRN-17 | Proteger los datos enviados al motor de lenguaje | Concern |

#### Arquitectura existente que se reutiliza (no se modifica)

| Elemento | Definido en | Para qué lo usa el asistente |
|---|---|---|
| API Gateway e Identity Provider | Iteración 1 (ADR-004, ADR-005) | Autenticar al usuario y exponer el asistente |
| Trip Query | Iteraciones 1 y 2 | Consultar el estado de un viaje (UC10) |
| Trip Command | Iteraciones 1, 2 y 4 | Aplicar un cambio confirmado (UC11) |
| Agency Integration | Iteración 4 (ADR-027) | Derivar casos a la agencia (UC13) |
| Audit Log | Iteración 4 (ADR-024) | Registrar acciones del asistente |

---

### 4. Estado del Design Backlog

El 100 % de los elementos de la tabla de drivers ingresa al *design backlog* en la columna **Not Yet Addressed**. El resto del backlog (UC1 a UC9, QA-1 a QA-11) conserva el estado que quedó al final de la Iteración 4 y no se vuelve a abordar.


## Step 2: Iteration goal

### 1. Definición del Goal

- **Iteration Goal:** **Incorporar el asistente virtual como módulo nuevo (UC10 a UC13), reutilizando sin modificar las capacidades existentes, y satisfacer primero la seguridad (QA-13, QA-14, CRN-16) y la privacidad (CRN-17), después la disponibilidad y la escalabilidad (QA-15, QA-17) y por último el rendimiento y la modificabilidad (QA-12, QA-16).**

---

### 2. Fundamento Metodológico

Siguiendo el principio *"let risk be your guide"*, se atacan primero los drivers de mayor riesgo. Acá el riesgo principal es la seguridad: el asistente actúa en nombre del usuario sobre datos personales y puede cambiar su itinerario. Un error en cómo se verifican los permisos o las confirmaciones es la decisión más costosa de revertir, y condiciona las demás.

---

### 3. Drivers Seleccionados para Guiar el Diseño

| Driver | Tipo | Fuerza arquitectónica sobre el asistente |
|---|---|---|
| **QA-13** (acceso a datos del usuario) | QA (H, H) | Los permisos se verifican **fuera del motor de lenguaje**: el texto del usuario nunca puede decidir qué datos se muestran. |
| **QA-14** (acciones con confirmación) | QA (H, M) | Un cambio solo se ejecuta tras una confirmación explícita del usuario, y queda auditado. |
| **CRN-16** (usar capacidades existentes) | Concern | El asistente consume las interfaces de Trip Query, Trip Command y Agency Integration con los permisos del usuario, sin modificarlas. |
| **CRN-17** (datos hacia el motor de lenguaje) | Concern | Hay que decidir qué datos de viaje salen del sistema hacia el motor y cuáles no. |
| **QA-17** (escalabilidad del asistente) | QA (H, M) | Ante una disrupción masiva, el asistente debe escalar sin quitarle recursos al panel (QA-2). |
| **QA-15** (falla del motor de lenguaje) | QA (M, M) | La caída del motor no puede afectar al panel ni dejar al usuario sin alternativa. |
| **QA-12** (latencia del asistente) | QA (M, M) | La respuesta incluye una llamada a un motor que no controlamos del todo. |
| **QA-16** (modificabilidad) | QA (M, M) | El motor de lenguaje debe poder cambiarse detrás de una interfaz estable. |
| **UC10, UC11, UC13** | Funcionalidad primaria | Definen qué debe poder hacer el asistente: consultar, modificar con confirmación y derivar a la agencia. |
| **CON-6** | Restricción | Solo los casos complejos se derivan a la agencia, así que hace falta un criterio para decidir cuándo escalar. |

Restricciones vigentes que se respetan: **CON-1** (acceso web y móvil) y **CON-4** (operación multirregión).

---

### 4. Drivers Diferidos y Fuera de Alcance

- **UC12** (problemas menores) es secundario y se resuelve combinando UC10 con reglas simples: se modela, pero no condiciona la estructura.
- **Fuera de alcance de esta iteración:**
  - Medir la calidad de las respuestas del asistente (por ejemplo, la tasa de resolución sin escalar).
  - El costo por consulta del motor de lenguaje.
  - Modificar reservas directamente en los sistemas de las aerolíneas (el asistente solo cambia el itinerario del usuario y, si hace falta, abre un caso con la agencia).


## Step 3: Elementos a refinar

### 1. Elemento Seleccionado

- **Elemento a refinar:** el **Assistant Service**, un elemento **nuevo** que todavía no existe en la arquitectura. En esta iteración se lo trata como una caja negra que se descompone.
- **Elementos existentes:** **no se refinan**. El asistente los consume a través de las interfaces ya definidas.

---

### 2. Tipo de Refinamiento

- **Tipo:** **Descomposición** (*top-down*) del Assistant Service, más la **definición de su integración** con los elementos existentes.

---

### 3. Justificación Metodológica

El Goal de la iteración es incorporar el asistente **sin modificar lo existente**. Eso fija el punto de partida: lo único que tiene que diseñarse desde cero es el Assistant Service y la forma en que se conecta con el resto.

| Elemento | Estado | Qué se hace en esta iteración | Drivers |
|---|---|---|---|
| **Assistant Service** | Nuevo | Descomponerlo en sus responsabilidades internas | UC10 a UC13, QA-12 a QA-17 |
| Integración con Trip Query, Trip Command y Agency Integration | Existentes | Definir cómo el asistente los invoca con los permisos del usuario, **sin cambiar sus interfaces** | CRN-16, QA-13 |
| Integración con el **motor de lenguaje** | Externo, nuevo | Definir cómo se conecta y qué datos le llegan | CRN-17, QA-15, QA-16 |
| Audit Log, API Gateway e Identity Provider | Existentes | Solo se consumen: auditoría de acciones, autenticación y exposición del asistente | QA-14, QA-13 |

```mermaid
flowchart LR
    subgraph CLIENTS [" Clientes "]
        WEB["Front-End Web"]
        MOB["Front-End Móvil"]
    end

    subgraph PERIM [" Perímetro (existente) "]
        GW["API Gateway"]
        IDP["Identity Provider"]
    end

    ASSIST["<b>Assistant Service</b><br/>(nuevo)"]
    LLM(["Motor de lenguaje<br/>(externo)"])

    subgraph EXIST [" Servicios existentes (no se modifican) "]
        QRY["Trip Query"]
        CMD["Trip Command"]
        AGY["Agency Integration"]
        AUD[("Audit Log")]
    end

    WEB --> GW
    MOB --> GW
    GW -.-> IDP
    GW --> ASSIST
    ASSIST --> LLM
    ASSIST --> QRY
    ASSIST --> CMD
    ASSIST --> AGY
    ASSIST -.-> AUD

    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef igual fill:#F1EFE8,stroke:#888780,color:#444441
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A,stroke-dasharray: 4 3
    class ASSIST nuevo
    class WEB,MOB,GW,IDP,QRY,CMD,AGY,AUD igual
    class LLM ext
```

> En verde, el elemento que se descompone. En gris, los existentes, que no cambian. Con línea punteada, el motor externo. Las conexiones son preliminares: cómo se invocan los servicios existentes (directo o a través del API Gateway) se decide en el Step 4.

La **topología de despliegue** de la Iteración 3 tampoco se modifica: el Assistant Service se despliega como los demás servicios (replicado en las tres zonas de cada región, ADR-008), y las decisiones sobre su escalado se toman en esta iteración.


## Step 4: Design concepts y alternativas descartadas

El asistente se integra como un servicio más de la arquitectura existente. Las decisiones son patrones y tácticas aplicados a los drivers de la iteración, con la seguridad primero.

### 1. Decisiones de diseño

| # | Decisión | Táctica / Patrón | Por qué | Drivers | ADR |
|---|---|---|---|---|---|
| D1 | El asistente usa un LLM con un **conjunto cerrado de herramientas** | *Limit exposure* | El modelo solo puede invocar tres operaciones: consultar un viaje, proponer un cambio y derivar a la agencia. No accede a datos ni APIs por su cuenta. | UC10, UC11, UC12, QA-13 | 031 |
| D2 | **Política de escalamiento por reglas** | Regla determinística | El sistema, y no el modelo, decide cuándo derivar a la agencia: pedido fuera de las capacidades del asistente, intentos fallidos repetidos, pedido explícito de un humano, o cambio que involucra reservas de terceros. | CON-6, UC13 | 031 |
| D3 | **Identidad del usuario propagada** | *Authenticate actors*, *Authorize actors*, *Limit access* | El asistente invoca Trip Query, Trip Command y Agency Integration **a través del API Gateway, con el token (JWT) del usuario**. El usuario y el viaje se toman del token y de la sesión, nunca del texto que genera el modelo. | QA-13, CRN-16 | 032 |
| D4 | **Confirmación en dos pasos controlada por el sistema** | *Authorize actors*, *Maintain audit trail*, *Inform actors* | El modelo solo **propone** el cambio. El sistema lo valida, genera el resumen y emite un token de confirmación de un solo uso, atado al contenido y con vencimiento. El cambio se aplica solo si el usuario lo confirma con una acción explícita en la interfaz. Se registran el pedido, la confirmación y el resultado. | QA-14, QA-13 | 033 |
| D5 | **Adaptador del motor de lenguaje** con interfaz estable y fallback | *Use an intermediary*, *Tailor interface*, *Timeout*, *Degradation* | El asistente habla con el motor mediante una interfaz propia, con un adaptador por proveedor. Si el motor tarda o falla, un timeout y un corte de circuito activan el fallback: un mensaje con las alternativas. | QA-15, QA-16, QA-12 | 034 |
| D6 | **Minimización de datos hacia el motor** | *Limit exposure* | Al motor solo viajan los datos del viaje estrictamente necesarios para la consulta, sin identificadores personales directos (nombre, email, documento). Además, el proveedor se elige con el criterio de que no retenga ni entrene con esos datos. | CRN-17, QA-13 | 035 |
| D7 | **Assistant Service sin estado, con conversación en almacén propio y escalado independiente** | *Increase resources*, *Introduce concurrency*, *Manage event rate*, *Prioritize events* | La conversación se guarda en un almacén propio con vencimiento, particionado por `traveler_id` (como en ADR-019). El servicio tiene su propio autoescalado y su límite de pedidos por usuario, y ante falta de capacidad el panel tiene prioridad sobre el asistente. | QA-17, QA-12, QA-13 | 036 |

### 2. Alternativas descartadas

| Alternativa | Se descarta porque |
|---|---|
| Intenciones y reglas sin LLM (vs D1) | Es más predecible y fácil de testear, pero cada frase nueva exige mantenimiento y no cubre bien la consulta en lenguaje libre (UC10 a UC12). |
| LLM con acceso directo a datos y APIs (vs D1) | El modelo podría pedir cualquier dato o invocar cualquier operación: viola QA-13. |
| Que el modelo decida cuándo derivar (vs D2) | Su criterio no es verificable ni auditable, y no garantiza CON-6. |
| Credenciales de servicio propias con permisos amplios (vs D3) | Si se manipula al modelo, accede a datos de cualquier usuario. |
| Llamadas internas directas, sin pasar por el Gateway (vs D3) | Crea un camino sin los controles del Gateway (autenticación, límite de pedidos). |
| Confirmación en lenguaje natural interpretada por el modelo (vs D4) | Un texto manipulado puede simular un "sí". |
| Sin confirmación (vs D4) | Viola QA-14. |
| Acoplar el asistente al SDK de un proveedor (vs D5) | Cambiar de proveedor obliga a modificar el asistente: viola QA-16. |
| Sin fallback ante fallas del motor (vs D5) | Una caída del motor deja al usuario sin alternativa: viola QA-15. |
| Enviar el viaje completo con datos personales (vs D6) | Expone al tercero más datos de los necesarios. |
| Estado de la conversación en el cliente (vs D7) | El cliente puede alterar el historial e inyectar mensajes falsos: viola QA-13. |
| Mismo despliegue y escalado que el panel (vs D7) | Una ráfaga de consultas al asistente le quita recursos al panel: viola QA-17. |

### 3. Costos asumidos

- El asistente es menos flexible que un LLM sin restricciones: solo hace lo que sus herramientas permiten.
- La confirmación agrega un paso para el usuario.
- Se agrega un componente (almacén de conversaciones) que guarda datos personales, por lo que su retención debe ser corta.
- Las respuestas del modelo siguen siendo no determinísticas. Se mitiga limitando lo que puede *hacer*, no garantizando lo que *dice*.
- Dependemos de un proveedor externo; se mitiga con el adaptador y el fallback.