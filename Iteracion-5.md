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

- **UC12** (problemas menores) es secundario: se resuelve con guías acotadas (D8) y las reglas de escalamiento (D2), y agrega un único componente (Guide Catalog).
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
| D1 | El asistente usa un LLM con un **conjunto cerrado de herramientas** | *Limit exposure* | El modelo solo puede invocar cuatro operaciones: listar viajes, consultar el detalle de un viaje, proponer un cambio y solicitar la derivación. | UC10, UC11, UC12, QA-13 | 031 |
| D2 | **Política de escalamiento por reglas** | Regla determinística | El sistema, y no el modelo, decide cuándo derivar a la agencia: pedido fuera de las capacidades del asistente, intentos fallidos repetidos, pedido explícito de un humano, o cambio que involucra reservas de terceros. | CON-6, UC13 | 031 |
| D3 | **Identidad del usuario propagada** | *Authenticate actors*, *Authorize actors*, *Limit access* | El asistente invoca Trip Query, Trip Command y Agency Integration **a través del API Gateway, con el token (JWT) del usuario**. El usuario y el viaje se toman del token y de la sesión, nunca del texto que genera el modelo. | QA-13, CRN-16 | 032 |
| D4 | **Confirmación en dos pasos controlada por el sistema** | *Authorize actors*, *Maintain audit trail*, *Inform actors* | El modelo solo **propone** el cambio. El sistema lo valida, genera el resumen y emite un token de confirmación de un solo uso, atado al contenido y con vencimiento. El cambio se aplica solo si el usuario lo confirma con una acción explícita en la interfaz. Se registran el pedido, la confirmación y el resultado. | QA-14, QA-13 | 033 |
| D5 | **Adaptador del motor de lenguaje** con interfaz estable y fallback | *Use an intermediary*, *Tailor interface*, *Timeout*, *Degradation* | El asistente habla con el motor mediante una interfaz propia, con un adaptador por proveedor. Si el motor tarda o falla, un timeout y un corte de circuito activan el fallback: un mensaje con las alternativas. | QA-15, QA-16, QA-12 | 034 |
| D6 | **Minimización de datos hacia el motor** | *Limit exposure* | Al motor solo viajan los datos del viaje estrictamente necesarios para la consulta, sin identificadores personales directos (nombre, email, documento). Además, el proveedor se elige con el criterio de que no retenga ni entrene con esos datos. | CRN-17, QA-13 | 035 |
| D7 | **Assistant Service sin estado, con conversación en almacén propio y escalado independiente** | *Increase resources*, *Introduce concurrency*, *Manage event rate*, *Prioritize events* | La conversación se guarda en un almacén propio con vencimiento, particionado por `traveler_id` (como en ADR-019). El servicio tiene su propio autoescalado y su límite de pedidos por usuario, y ante falta de capacidad el panel tiene prioridad sobre el asistente. | QA-17, QA-12, QA-13 | 036 |
| D8 | **Guías acotadas para problemas menores** | *Limit exposure* | Los pasos que sugiere el asistente ante un problema menor salen de un conjunto cerrado de guías mantenido por el equipo (por ejemplo: cancelación de vuelo, conexión perdida, reserva duplicada), que el sistema entrega al modelo como contexto. El modelo no inventa procedimientos. Si ninguna guía aplica, se deriva a la agencia (D2). | UC12, CRN-20, CON-6 | 031 |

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
| Que el modelo sugiera pasos con su propio conocimiento (vs D8) | Puede inventar procedimientos incorrectos, y no es verificable ni auditable. |

### 3. Costos asumidos

- El asistente es menos flexible que un LLM sin restricciones: solo hace lo que sus herramientas permiten.
- La confirmación agrega un paso para el usuario.
- Se agrega un componente (almacén de conversaciones) que guarda datos personales, por lo que su retención debe ser corta.
- Las respuestas del modelo siguen siendo no determinísticas. Se mitiga limitando lo que puede *hacer*, no garantizando lo que *dice*.
- Dependemos de un proveedor externo; se mitiga con el adaptador y el fallback.

## Step 5: Instanciación

En este paso se descompone el **Assistant Service** en componentes con responsabilidades concretas y se definen sus interfaces con los elementos existentes, que **no se modifican**.

### 1. Componentes y responsabilidades

#### Dentro del Assistant Service (nuevos)

| Componente | Responsabilidad | Decisión |
|---|---|---|
| **Conversation API** | Recibe los mensajes del viajero y las confirmaciones. Toma la identidad del usuario del token validado por el API Gateway y aplica el límite de pedidos por usuario. | D3, D7 |
| **Conversation Manager** | Orquesta cada turno: arma el contexto, llama al motor de lenguaje, interpreta si el modelo pide una herramienta y devuelve la respuesta. | D1, D8 |
| **Tool Executor** | Ejecuta las herramientas del conjunto cerrado. Valida los parámetros contra un esquema y **agrega la identidad del usuario desde la sesión**, nunca desde el texto del modelo. Invoca a los servicios existentes con el token del usuario. | D1, D3 |
| **Action Confirmation Manager** | Guarda los cambios propuestos como "acciones pendientes", genera el resumen, emite el token de confirmación (un solo uso, atado al contenido y con vencimiento) y ejecuta el cambio solo cuando llega la confirmación. | D4 |
| **Escalation Policy** | Aplica las reglas que deciden cuándo derivar a la agencia, arma el resumen de la conversación y solicita la apertura del caso. | D2 |
| **Language Model Port y adaptadores** | Interfaz estable hacia el motor de lenguaje, con un adaptador por proveedor. Aplica timeout y corte de circuito, y activa el fallback. | D5 |
| **Data Minimizer** | Prepara lo que se envía al motor: solo los datos de viaje necesarios, sin identificadores personales directos. | D6 |
| **Conversation Store** | Guarda el historial de cada conversación y las acciones pendientes, con vencimiento, particionado por `traveler_id`. Instancia propia, separada de la caché de Trip Query. | D7 |
| **Audit Publisher** | Registra pedidos, confirmaciones y resultados en el Audit Log existente. | D4 |
| **Guide Catalog** | Conjunto cerrado de guías de ayuda para problemas menores. El Conversation Manager elige la guía que corresponde al tema y la entrega al motor como contexto. Si ninguna aplica, activa la derivación. | D8 |

#### Elementos existentes que se usan (sin cambios de diseño)

| Elemento | Qué se necesita |
|---|---|
| **API Gateway** | Una ruta nueva hacia el Assistant Service (configuración, no cambio de diseño). |
| **Trip Query, Trip Command, Agency Integration** | Se invocan por sus interfaces actuales, a través del Gateway y con el token del usuario. |
| **Audit Log** | Recibe los registros del asistente. |
| **Front-End Web y Móvil** | Se agrega una pantalla de chat y un botón de confirmación. Es funcionalidad nueva del cliente y no altera lo anterior. |
| **Motor de lenguaje** | Servicio externo, elegido con el criterio de D6. |

La topología de despliegue **no cambia**: el Assistant Service se despliega como los demás servicios (replicado en las tres zonas, ADR-008), con su propio autoescalado (D7). El Conversation Store se despliega replicado en las tres zonas, con vencimiento de 24 horas (supuesto del grupo).

---

### 2. Herramientas del asistente (conjunto cerrado)

| Herramienta | Qué hace | Quién la ejecuta | Confirmación |
|---|---|---|---|
| `consultar_viajes` | Lista los viajes del usuario | Trip Query | No |
| `consultar_viaje(viajeId)` | Devuelve el detalle de un viaje | Trip Query | No |
| `proponer_cambio(viajeId, cambio)` | **No modifica nada**: crea una acción pendiente con su resumen | Action Confirmation Manager | La ejecución posterior sí la requiere |
| `solicitar_derivacion(motivo)` | Pide a la Escalation Policy evaluar la derivación a la agencia | Escalation Policy | No (se informa al usuario) |

Ninguna herramienta recibe el identificador del usuario como parámetro: sale siempre de la sesión.

---

### 3. Interfaces

#### Cliente → API Gateway → Assistant Service (REST, preliminar)

| Operación | Descripción | Respuestas |
|---|---|---|
| `POST /v1/asistente/mensajes` | Envía un mensaje. Respuesta: texto del asistente y, si corresponde, una acción pendiente (`accionId`, resumen, vencimiento) | 200, 401, 403, 429, 503 (con alternativas de fallback) |
| `POST /v1/asistente/acciones/{accionId}/confirmar` | Confirma una acción pendiente. Solo la acepta si el token pertenece al usuario autenticado y no venció | 200, 403, 404, 410 (vencida) |
| `POST /v1/asistente/acciones/{accionId}/cancelar` | Descarta la acción pendiente | 204, 404 |

#### Assistant Service → motor de lenguaje (puerto)

| Aspecto | Definición |
|---|---|
| Operación | `generar(contexto, herramientasDisponibles)` |
| Resultado | Un texto de respuesta, o una solicitud de herramienta con sus parámetros |
| Condiciones | Tiempo máximo de espera; ante falla o demora, se activa el fallback (D5) |
| Estabilidad | La interfaz es propia del sistema: cambiar de proveedor solo implica un adaptador nuevo |

#### Assistant Service → servicios existentes

| Herramienta | Interfaz existente que usa | Definida en |
|---|---|---|
| `consultar_viajes` | `GET /v1/viajeros/me/viajes` | Iteración 4 |
| `consultar_viaje` | `GET /v1/viajes/{id}` | Iteración 2 y ADR-025 |
| Ejecución de un cambio confirmado | Interfaz de gestión manual de reservas de Trip Command | Iteración 4 (UC3) |
| Derivación a la agencia | Interfaz de "abrir un caso con la agencia" | Iteración 4 (UC6, ADR-027) |

Todas se invocan a través del API Gateway, con el token del usuario.

---

### 4. Flujo de UC11 con estos elementos

1. El viajero escribe "cambiá mi hotel a las fechas X" y el cliente envía el mensaje.
2. El Conversation API toma la identidad del token y el Conversation Manager arma el contexto.
3. El Data Minimizer prepara los datos y se llama al motor de lenguaje, que pide la herramienta `proponer_cambio`.
4. El Tool Executor valida los parámetros y el Action Confirmation Manager guarda la acción pendiente con su resumen.
5. El asistente muestra el resumen y un botón de confirmación.
6. El viajero confirma con el botón: el cliente llama a `.../confirmar`.
7. El sistema verifica que el token pertenece al usuario y que no venció, y ejecuta el cambio en Trip Command con el token del usuario.
8. El Audit Publisher registra el pedido, la confirmación y el resultado.

Si el viajero no confirma, la acción vence y no se ejecuta nada.

---

### 5. Supuestos a validar sobre lo existente

La iteración se apoya en tres comportamientos de elementos ya diseñados. Si alguno no se cumple, **no se modifica lo anterior**: se registra como preocupación nueva y se resuelve con un ADR nuevo.

| Supuesto | Si no se cumple |
|---|---|
| Trip Command verifica que el viaje pertenezca al usuario a partir del token que reenvía el Gateway | Se agrega la verificación en el asistente y se registra un ADR que extiende el diseño |
| El Audit Log admite registros escritos por el asistente | El asistente guarda su propio registro de auditoría inmutable |
| Agency Integration acepta un texto de contexto además de los datos del viaje | El resumen se incluye en la descripción del caso |

---

### 6. Nuevas Preocupaciones Arquitectónicas Detectadas (New Concerns)

- **CRN-18 (Contenido no confiable en los datos del viaje):** los datos de las reservas provienen de correos y de proveedores externos, y podrían incluir texto pensado para manipular al modelo ("inyección indirecta"). Se mitiga porque el conjunto de herramientas es cerrado y los cambios requieren confirmación (D1, D4), pero hay que tratar esos textos como datos y no como instrucciones.
- **CRN-19 (Compatibilidad con las interfaces existentes):** verificar los tres supuestos de la sección 5 contra el diseño y, más adelante, contra los contratos del prototipo.

---

### 7. Trazabilidad con los drivers de la iteración

| Driver | Cómo lo cubren los componentes |
|---|---|
| QA-13 | Identidad desde la sesión (Tool Executor), herramientas cerradas, llamadas con el token del usuario a través del Gateway |
| QA-14 | Action Confirmation Manager con token de un solo uso y Audit Publisher |
| CRN-16 | Tool Executor y las interfaces existentes, sin cambios |
| CRN-17 | Data Minimizer y la elección del proveedor |
| QA-17 | Assistant Service sin estado, Conversation Store particionado, autoescalado propio, límite por usuario |
| QA-15 | Language Model Port con timeout, corte de circuito y fallback |
| QA-12 | Datos mínimos al motor, timeout y servicio sin estado |
| QA-16 | Language Model Port y un adaptador por proveedor |
| UC10, UC11, UC13, CON-6 | Herramientas, Action Confirmation Manager y Escalation Policy |
| UC12, CRN-20 | Guide Catalog, Conversation Manager y Escalation Policy |


## Step 6: Sketch de vistas y registro de decisiones

En este paso se documentan las vistas del Assistant Service y se registran las decisiones del Step 4 como ADRs en formato MADR.

### 1. Vista de componentes y conectores: Assistant Service

Muestra el interior del Assistant Service y cómo se conecta con los elementos existentes. En verde, los componentes nuevos. En gris, los existentes (sin cambios). Con línea punteada, el motor externo. Todas las llamadas a servicios existentes pasan por el API Gateway con el token del usuario (D3); se dibuja dos veces el mismo elemento para no cruzar líneas.

```mermaid
flowchart LR
    subgraph CLIENTS [" Clientes "]
        WEB["Front-End Web<br/>(chat + confirmar)"]
        MOB["Front-End Móvil<br/>(chat + confirmar)"]
    end

    GW1["API Gateway<br/>(entrada)"]

    subgraph ASSIST [" Assistant Service (nuevo) "]
        API["Conversation API"]
        MGR["Conversation Manager"]
        TOOL["Tool Executor"]
        CONF["Action Confirmation<br/>Manager"]
        ESC["Escalation Policy"]
        MIN["Data Minimizer"]
        PORT["Language Model Port<br/>+ adaptadores"]
        PUB["Audit Publisher"]
        STORE[("Conversation Store")]
        GUIDE["Guide Catalog"]
    end

    LLM(["Motor de lenguaje<br/>(externo)"])

    GW2["API Gateway<br/>(llamadas con token del usuario)"]

    subgraph EXIST [" Servicios existentes (sin cambios) "]
        QRY["Trip Query"]
        CMD["Trip Command"]
        AGY["Agency Integration"]
        AUD[("Audit Log")]
    end

    WEB --> GW1
    MOB --> GW1
    GW1 --> API
    API --> MGR
    MGR --> MIN
    MIN --> PORT
    PORT -.-> LLM
    MGR --> TOOL
    MGR --> ESC
    MGR <--> STORE
    TOOL --> CONF
    CONF <--> STORE
    TOOL --> GW2
    CONF --> TOOL
    ESC --> TOOL
    GW2 --> QRY
    GW2 --> CMD
    GW2 --> AGY
    CONF --> PUB
    MGR --> GUIDE
    PUB -.-> AUD

    classDef nuevo fill:#E1F5EE,stroke:#1D9E75,stroke-width:2px,color:#085041
    classDef igual fill:#F1EFE8,stroke:#888780,color:#444441
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A,stroke-dasharray: 4 3
    class API,MGR,TOOL,CONF,ESC,MIN,PORT,PUB,STORE,GUIDE nuevo
    class WEB,MOB,GW1,GW2,QRY,CMD,AGY,AUD igual
    class LLM ext
```

> Cómo leerlo: el Conversation Manager orquesta cada turno. Antes de llamar al motor pasa por el Data Minimizer (D6). Las herramientas las ejecuta el Tool Executor, que agrega la identidad desde la sesión (D3). Los cambios pasan siempre por el Action Confirmation Manager, que solo ejecuta tras la confirmación del usuario (D4).

La **vista de despliegue no cambia** respecto de la Iteración 3: el Assistant Service y el Conversation Store se despliegan como el resto, replicados en las tres zonas de cada región.

---

### 2. Secuencia: un cambio con confirmación (QA-14, QA-13)

```mermaid
sequenceDiagram
    autonumber
    actor V as Viajero
    participant GW as API Gateway
    participant API as Conversation API
    participant MGR as Conversation Manager
    participant LLM as Language Model Port
    participant TOOL as Tool Executor
    participant CONF as Action Confirmation
    participant CMD as Trip Command
    participant AUD as Audit Log

    rect rgba(66, 135, 245, 0.18)
    Note over V,CONF: Propuesta del cambio
    V->>GW: POST /v1/asistente/mensajes (JWT)
    GW->>API: mensaje + identidad validada
    API->>MGR: turno(usuario de la sesión, mensaje)
    MGR->>LLM: generar(datos mínimos, herramientas)
    LLM-->>MGR: solicita proponer_cambio(viajeId, cambio)
    MGR->>TOOL: ejecutar herramienta
    TOOL->>CONF: crear acción pendiente (usuario de la sesión)
    CONF-->>V: resumen + botón confirmar (vence en pocos minutos)
    Note over CONF: No se modificó nada todavía
    end

    rect rgba(29, 158, 117, 0.20)
    Note over V,AUD: Confirmación explícita
    V->>GW: POST .../acciones/{id}/confirmar (JWT)
    GW->>API: confirmación + identidad validada
    API->>CONF: confirmar(accionId, usuario)
    CONF->>CONF: verifica dueño, vencimiento y un solo uso
    CONF->>TOOL: ejecutar cambio confirmado
    TOOL->>GW: pedido a Trip Command (token del usuario)
    GW->>CMD: aplicar cambio
    CMD-->>V: cambio aplicado
    CONF->>AUD: registra pedido, confirmación y resultado
    end

    rect rgba(224, 75, 75, 0.20)
    Note over V,CONF: Si otro usuario o un texto manipulado intenta confirmar
    V->>GW: confirmar con otro token
    GW->>API: identidad de otra persona
    API->>CONF: confirmar(accionId, otro usuario)
    CONF-->>V: 403, no se ejecuta nada, se registra el intento
    end
```

---

### 3. Secuencia: falla del motor de lenguaje (QA-15)

```mermaid
sequenceDiagram
    autonumber
    actor V as Viajero
    participant GW as API Gateway
    participant API as Conversation API
    participant MGR as Conversation Manager
    participant PORT as Language Model Port
    participant LLM as Motor de lenguaje

    V->>GW: POST /v1/asistente/mensajes
    GW->>API: mensaje + identidad
    API->>MGR: turno
    MGR->>PORT: generar(contexto)
    PORT->>LLM: solicitud
    Note over PORT,LLM: Sin respuesta dentro del tiempo máximo
    PORT-->>MGR: timeout, se abre el corte de circuito
    MGR-->>API: fallback con alternativas
    API-->>V: 503 + "contactar a la agencia" o "usar el panel"

    rect rgba(29, 158, 117, 0.20)
    Note over V,PORT: Mientras el circuito está abierto
    V->>GW: nuevo mensaje
    GW->>API: mensaje
    API->>MGR: turno
    MGR-->>V: fallback inmediato, sin llamar al motor
    end
```

> El panel de viajes (Trip Query) no participa de este flujo: sigue respondiendo con normalidad (QA-15).

---

### 4. Decisiones registradas (ADRs)

Los ADRs de esta iteración se registran en la página [ADRs IT5](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5), a continuación de la numeración existente. Los ADR-001 a ADR-030 no se modifican.

| ADR | Título | Decisiones del Step 4 |
|---|---|---|
| [ADR-031](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-031-llm-con-herramientas-cerradas-y-escalamiento-por-reglas) | LLM con herramientas cerradas y escalamiento por reglas | D1, D2, D8 |
| [ADR-032](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-032-identidad-del-usuario-propagada-a-los-servicios-existentes) | Identidad del usuario propagada a los servicios existentes | D3 |
| [ADR-033](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-033-confirmaci%C3%B3n-de-acciones-en-dos-pasos-controlada-por-el-sistema) | Confirmación de acciones en dos pasos controlada por el sistema | D4 |
| [ADR-034](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-034-adaptador-del-motor-de-lenguaje-con-interfaz-estable-y-fallback) | Adaptador del motor de lenguaje, con interfaz estable y fallback | D5 |
| [ADR-035](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-035-minimizaci%C3%B3n-de-datos-enviados-al-motor-de-lenguaje) | Minimización de datos enviados al motor de lenguaje | D6 |
| [ADR-036](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/ADRs-IT5#adr-036-assistant-service-sin-estado-conversaci%C3%B3n-en-almac%C3%A9n-propio-y-escalado-independiente) | Assistant Service sin estado, conversación en almacén propio y escalado independiente | D7 |

## Step 7: Análisis y Design Kanban

### 1. Revisión del Objetivo

- **¿Se cumplió el Iteration Goal?** **Sí, a nivel de diseño.** El asistente quedó incorporado como un módulo nuevo (Assistant Service) que reutiliza Trip Query, Trip Command y Agency Integration sin cambiar sus interfaces, y se resolvió primero la seguridad (QA-13, QA-14, CRN-16), después la privacidad, la disponibilidad y la escalabilidad, y por último el rendimiento y la modificabilidad.
- **¿Se respetó la restricción de no modificar lo anterior?** Sí. Las Iteraciones 1 a 4 y los ADR-001 a ADR-030 no se editaron. Lo nuevo se extiende con ADR-031 a ADR-036.
- **¿Se verificaron las medidas numéricas?** **No todavía.** Los valores de QA-12 a QA-17 son supuestos del grupo (5 s, 3 días-persona, 5×, 5 minutos de vencimiento de una confirmación, 24 horas de retención de la conversación) y se validan con el prototipo.

---

### 2. Análisis por driver

| Driver | Cómo se cumple la medida | Qué falta validar |
|---|---|---|
| **QA-13** (100 % de pedidos ajenos rechazados) | Herramientas cerradas (ADR-031), identidad tomada del token y de la sesión (ADR-032) y llamadas a través del Gateway | Que Trip Command verifique el dueño del viaje a partir del token (supuesto del Step 5, CRN-19) |
| **QA-14** (100 % con confirmación y auditados) | El modelo solo propone. Confirma el usuario con una acción explícita, con token de un solo uso (ADR-033) | Pruebas de confirmación ajena, repetida y vencida |
| **QA-15** (alternativas en ≤ 5 s) | Timeout, corte de circuito y fallback (ADR-034). El panel no participa del flujo | El valor real del timeout |
| **QA-16** (≤ 3 días-persona) | Language Model Port y un adaptador por proveedor (ADR-034) | Cambiar de proveedor en el prototipo, como prueba |
| **QA-17** (5× sin degradar el panel) | Servicio sin estado, almacén propio, autoescalado independiente y prioridad del panel (ADR-036) | Prueba de carga con el prototipo |
| **QA-12** (p95 ≤ 5 s) | Datos mínimos al motor, servicio sin estado y timeout | **La latencia real depende del proveedor de lenguaje**: no se puede garantizar solo con diseño |
| **CRN-16 / CRN-17** | ADR-032 y ADR-035 | Verificar las interfaces existentes (CRN-19) y las condiciones de retención del proveedor |
| **UC10, UC11, UC13, CON-6** | Herramientas, Action Confirmation Manager y Escalation Policy | Probarlos con el prototipo |
| **UC12** | Guías acotadas (D8) y reglas de escalamiento (ADR-031) | Redactar las guías del prototipo |

---

### 3. Riesgos y costos que dejó la iteración

| Riesgo | Origen | Se aborda en |
|---|---|---|
| El texto de reservas, correos y proveedores puede intentar manipular al modelo | CRN-18 | Se mitiga con ADR-031 y ADR-033. Pruebas en el prototipo |
| Si Trip Command no verifica el dueño del viaje, el asistente tiene que hacerlo | ADR-032 | CRN-19 |
| El historial de conversaciones guarda datos personales | ADR-036 | Retención corta (24 horas, supuesto) |
| El texto libre del usuario puede contener datos personales y llega igual al proveedor | ADR-035 | Verificar las condiciones del proveedor |
| La latencia depende de un tercero | ADR-034, ADR-035 | Prototipo (QA-12) |

---

### 4. Design Kanban

| Not Yet Addressed | Partially Addressed | Completely Addressed (a nivel de diseño) |
|---|---|---|
| **CRN-19** (a validar con el prototipo) | **QA-12** (la latencia depende del proveedor)<br>**CRN-18** (mitigado, no eliminado) | **UC10** a **UC13**<br>**QA-13** a **QA-17**<br>**CRN-16**, **CRN-17**, **CRN-20**<br>**CON-6** |

> "Completamente abordado" significa que el diseño cubre el escenario con decisiones registradas. No significa que las medidas se hayan verificado: eso queda para el prototipo.

El resto del backlog (UC1 a UC9, QA-1 a QA-11, CON-1 a CON-5, CRN-1 a CRN-15) conserva el estado que tenía al final de la Iteración 4.

---

### 5. Nuevas Preocupaciones Arquitectónicas Generadas (New Concerns)

Además de CRN-18 y CRN-19 (Step 5):

- **CRN-20 (Fuente de los pasos a sugerir en UC12):** el asistente no debe depender solo de lo que "sabe" el modelo. Se resuelve en esta iteración con guías acotadas (D8, ADR-031).

Quedan **fuera de alcance**, como se indicó en el Step 2, la medición de la calidad de las respuestas y el costo por consulta del motor de lenguaje. Si se retoman, se registran como una preocupación nueva (CRN-21 en adelante).

---

### 6. Próximos pasos

- **Prototipo:** un camino vertical simple pero funcional, con el motor de lenguaje reemplazable por un simulador para poder probarlo sin depender de un tercero. Debería mostrar: consultar un viaje (UC10), proponer y confirmar un cambio (UC11), la derivación a la agencia (UC13) y el fallback ante la falla del motor (QA-15).
- **Contratos:** agregar las operaciones del asistente (`/v1/asistente/...`) a la especificación OpenAPI, de acuerdo con el enfoque spec-first del ADR-026.