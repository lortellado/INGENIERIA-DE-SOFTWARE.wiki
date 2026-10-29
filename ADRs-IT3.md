<a id="adr-015"></a>

# ADR-015: Ingesta de Correos por Notificaciones Push

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
En la Iteración 1 se definió que Email Ingestion sondea las casillas de los usuarios. Con 15 millones de cuentas y una cota de 5 minutos, eso equivale a unas 50.000 consultas por segundo a los proveedores de correo, lo que supera sus límites de uso y es muy costoso. Además, la gran mayoría de esas consultas devolvería "sin correos nuevos".

## Drivers de la decisión
* **QA-1:** Actualizaciones visibles en menos de 5 minutos.
* **QA-5:** Escalar a 15 millones de cuentas.
* **CON-3:** Interoperar con los mecanismos que ofrecen los proveedores de correo.
* **CON-5:** Operar solo sobre casillas autorizadas.

## Opciones consideradas
* **Opción 1:** Sondear todas las casillas cada 5 minutos.
* **Opción 2:** Sondear con frecuencia variable (más seguido a usuarios con viajes próximos).
* **Opción 3:** Notificaciones push del proveedor (Gmail, Microsoft Graph, IMAP IDLE) + un sondeo de reconciliación cada 6 horas.

## Decisión
Opción elegida: **"Opción 3: Notificaciones push + reconciliación"**, porque el proveedor avisa en segundos cuando llega un correo y solo se consulta la casilla que cambió. El sondeo cada 6 horas recupera las notificaciones que se pierdan.

### Consecuencias
* Positivas:
  * La carga sobre los proveedores es proporcional a los correos que llegan, no a la cantidad de cuentas.
  * El aviso llega en segundos, con amplio margen para la cota de QA-1.
* Negativas:
  * Las suscripciones vencen y hay que renovarlas (genera CRN-13).
  * Se necesita un componente público que reciba las notificaciones (Webhook Receiver).

## Pros y contras de las opciones
* **Opción 1 (Sondeo fijo):** Bueno porque es simple y funciona con cualquier proveedor. Malo porque es inviable a esta escala.
* **Opción 2 (Sondeo variable):** Bueno porque reduce la carga. Malo porque los usuarios sin viajes próximos podrían superar los 5 minutos y la carga sigue creciendo con las cuentas.
* **Opción 3 (Push):** Bueno porque escala y es rápido. Malo porque depende de los mecanismos de cada proveedor.

## Enlaces
* Modifica la estrategia de ingesta de ADR-006 (Iteración 1)
* Relacionado con ADR-027 (Renovación de suscripciones, Iteración 4)

---

<a id="adr-016"></a>

# ADR-016: Transactional Outbox y Eventos Autocontenidos

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
Al revisar la Iteración 2 detectamos dos problemas (CRN-12). Primero, Trip Command guarda en PostgreSQL y después publica en Kafka en dos pasos separados: si el servicio falla entre ambos, el evento se pierde y el panel queda desactualizado. Segundo, el evento `TripUpdated` solo lleva IDs, así que Trip Query tendría que consultar sincrónicamente a Trip Command, lo que contradice el ADR-002.

## Drivers de la decisión
* **QA-1:** Actualizaciones visibles en menos de 5 minutos.
* **QA-4:** La lectura no puede depender de la escritura.
* **CRN-12:** Publicación confiable y autocontenida de eventos.

## Opciones consideradas
* **Opción 1:** Guardar y publicar en dos pasos (situación actual).
* **Opción 2:** Transacción distribuida (2PC) entre PostgreSQL y Kafka.
* **Opción 3:** Transactional Outbox: el viaje y su evento se guardan en la misma transacción, y un proceso aparte (Outbox Relay) publica los eventos pendientes. Además, el evento lleva el estado completo del viaje.

## Decisión
Opción elegida: **"Opción 3: Transactional Outbox + Event-Carried State Transfer"**, porque si el servicio cae, el evento ya quedó guardado y se publica cuando se recupera. Al llevar el viaje completo, Trip Query actualiza su copia sin llamar a nadie.

### Consecuencias
* Positivas:
  * Ningún cambio confirmado se pierde.
  * Trip Query queda totalmente desacoplado de Trip Command.
* Negativas:
  * Los eventos son más grandes.
  * Se agrega un componente (Outbox Relay).

## Pros y contras de las opciones
* **Opción 1 (Dos pasos):** Bueno porque es simple. Malo porque pierde eventos ante fallas.
* **Opción 2 (2PC):** Bueno porque garantiza atomicidad. Malo porque Kafka no lo soporta de forma nativa y acopla la disponibilidad de la base con la del broker.
* **Opción 3 (Outbox):** Bueno porque es confiable sin coordinación distribuida. Malo porque suma un proceso.

## Enlaces
* Corrige ADR-013 (Iteración 2)
* Relacionado con ADR-017 (Idempotencia)

---

<a id="adr-017"></a>

# ADR-017: Resiliencia de Mensajería y ante Proveedores Externos

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
Kafka garantiza que cada mensaje se entrega al menos una vez, así que un consumidor puede recibir el mismo mensaje dos veces. Además, los proveedores externos pueden tardar o caerse, y algunos mensajes pueden fallar siempre. Sin un manejo explícito, esto genera duplicados, bloqueos o fallas en cascada.

## Drivers de la decisión
* **CRN-3:** Tolerar fallas y latencia de terceros.
* **CRN-11:** Reintentos y manejo de mensajes fallidos.
* **CRN-6:** No duplicar reservas.
* **QA-4:** Disponibilidad.

## Opciones consideradas
* **Opción 1:** Reintentar sin límite y confiar en que no haya duplicados.
* **Opción 2:** Descartar los mensajes que fallan.
* **Opción 3:** Consumidores idempotentes, reintentos con *backoff* exponencial, Dead Letter Queue, y timeout + circuit breaker + bulkhead por proveedor.

## Decisión
Opción elegida: **"Opción 3"**, porque cada consumidor descarta los eventos que ya procesó, los fallos transitorios se reintentan sin saturar al proveedor y los mensajes que fallan siempre van a una DLQ sin bloquear al resto. Si un proveedor cae, el circuito se abre y los demás proveedores no se ven afectados.

### Consecuencias
* Positivas:
  * No se pierden ni se duplican reservas.
  * La caída de un proveedor queda aislada.
* Negativas:
  * Hay que revisar periódicamente los mensajes en la DLQ.

## Pros y contras de las opciones
* **Opción 1 (Reintentos sin límite):** Bueno porque no descarta nada. Malo porque agota recursos y genera fallas en cascada.
* **Opción 2 (Descartar):** Bueno porque es simple. Malo porque se pierden reservas.
* **Opción 3:** Bueno porque es confiable y aísla fallas. Malo porque agrega lógica en cada consumidor.

## Enlaces
* Amplía ADR-003 (Bus de eventos, Iteración 1)

---

<a id="adr-018"></a>

# ADR-018: Replicación, Failover y Degradación Controlada

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
Los servicios ya tienen varias réplicas (ADR-008), pero la Command DB, la Read DB y Kafka siguen siendo puntos únicos de falla. Con un presupuesto de 5 minutos por mes, una sola recuperación manual (~15 minutos) consume el presupuesto de tres meses.

## Drivers de la decisión
* **QA-4:** Máximo 5 minutos de inactividad no planificada por mes.

## Opciones consideradas
* **Opción 1:** Backups periódicos con restauración manual.
* **Opción 2:** Réplica asíncrona con failover manual.
* **Opción 3:** PostgreSQL con réplica sincrónica en otra zona y failover automático; Read DB y Kafka replicados en 3 zonas; degradación controlada si falla la escritura.

## Decisión
Opción elegida: **"Opción 3"**, porque la recuperación es automática y en segundos, y la réplica sincrónica evita perder datos confirmados. Si falla la escritura, el panel sigue mostrando la última versión y los eventos esperan en Kafka.

### Consecuencias
* Positivas:
  * La caída de una zona no interrumpe la lectura ni pierde datos.
  * El usuario nunca ve un error por una falla de ingesta.
* Negativas:
  * La réplica sincrónica agrega algo de latencia a las escrituras.
  * Mayor costo de infraestructura.

## Pros y contras de las opciones
* **Opción 1 (Backups):** Bueno por su bajo costo. Malo porque restaurar lleva horas.
* **Opción 2 (Failover manual):** Bueno porque es más simple. Malo porque depende de una persona y puede perder datos.
* **Opción 3:** Bueno porque es automático y sin pérdida. Malo porque cuesta más.

## Enlaces
* Amplía ADR-008 (Redundancia activa, Iteración 1) y ADR-013 (Persistencia, Iteración 2)

---

<a id="adr-019"></a>

# ADR-019: Autoescalado, Particionado, Control de Carga y Caché

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
Ante disrupciones masivas la carga puede multiplicarse (supuesto: 5×), y durante ese pico hay que mantener la latencia (≤ 800 ms en web, FCP < 1,4 s en móvil) y la frescura. Una capacidad fija dimensionada para el pico es cara y no aguanta un pico mayor al previsto.

## Drivers de la decisión
* **QA-5:** Picos dramáticos de carga.
* **QA-2 / QA-3:** Latencia web y móvil.
* **CRN-10:** Caché del modelo de lectura.

## Opciones consideradas
* **Opción 1:** Capacidad fija dimensionada para el pico.
* **Opción 2:** Escalado vertical (máquinas más grandes).
* **Opción 3:** Autoescalado horizontal (por pedidos/s en lectura y por *lag* de Kafka en consumidores), particionado por `traveler_id`, rate limiting con descarte priorizado, caché en Redis y CDN.

## Decisión
Opción elegida: **"Opción 3"**, porque la capacidad sigue a la demanda, la carga se reparte entre nodos y, si aun así se supera la capacidad, se descarta primero el tráfico no crítico para preservar la consulta del itinerario. La caché y la CDN sostienen la latencia durante el pico.

### Consecuencias
* Positivas:
  * Se paga capacidad solo cuando se necesita.
  * La consulta del itinerario se preserva incluso en un pico extremo.
* Negativas:
  * El autoescalado tarda unos segundos en reaccionar; Kafka absorbe la carga mientras tanto.
  * La caché puede mostrar datos con unos segundos de atraso (dentro de QA-1).

## Pros y contras de las opciones
* **Opción 1 (Capacidad fija):** Bueno porque es predecible. Malo porque es cara y falla si el pico supera lo estimado.
* **Opción 2 (Escalado vertical):** Bueno porque no requiere particionar. Malo porque tiene un techo físico y no mejora la disponibilidad.
* **Opción 3:** Bueno porque es elástico y preserva lo crítico. Malo porque es más complejo de operar.

## Enlaces
* Relacionado con ADR-010 (Clientes, Iteración 2)
* Ampliado por ADR-030 (Escalado programado, Iteración 4)

---

<a id="adr-020"></a>

# ADR-020: Multirregión Activo-Activo con Región "Home"

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
El sistema es de uso global y tiene que estar preparado para operar en varias regiones (CON-4). Una sola región es un punto único de falla ante una caída regional, y los usuarios lejanos no cumplirían la latencia.

## Drivers de la decisión
* **QA-10:** Operación multirregión con latencia local.
* **CON-4:** Operación global.
* **QA-4:** Disponibilidad ante la caída de una región.
* **CRN-6:** Mantener la consistencia para deduplicar reservas.

## Opciones consideradas
* **Opción 1:** Una sola región con varias zonas.
* **Opción 2:** Multirregión activo-pasivo.
* **Opción 3:** Multirregión activo-activo con escritura en cualquier región.
* **Opción 4:** Multirregión activo-activo con región "home" por usuario.

## Decisión
Opción elegida: **"Opción 4: Activo-activo con región home"**, porque todas las regiones atienden tráfico, pero cada usuario escribe solo en su región, con réplica asíncrona en una secundaria. Así se gana disponibilidad y latencia local sin conflictos de escritura.

### Consecuencias
* Positivas:
  * Si cae una región, sus usuarios pasan a la secundaria en 1–2 minutos.
  * Cada usuario es atendido cerca de donde está.
* Negativas:
  * Ante la caída total de una región pueden perderse los últimos segundos de cambios; el sondeo de reconciliación (ADR-015) los recupera.

## Pros y contras de las opciones
* **Opción 1 (Una región):** Bueno porque es simple. Malo porque una caída regional viola QA-4.
* **Opción 2 (Activo-pasivo):** Bueno porque no tiene conflictos. Malo porque la región pasiva queda ociosa y no mejora la latencia.
* **Opción 3 (Escritura en cualquier región):** Bueno por la máxima localidad. Malo porque dos regiones podrían modificar el mismo viaje a la vez, rompiendo la deduplicación (ADR-013).
* **Opción 4 (Región home):** Bueno porque combina disponibilidad y consistencia. Malo porque la réplica entre regiones es asíncrona.

## Enlaces
* Amplía ADR-008 (Redundancia activa, Iteración 1)
* Relacionado con ADR-029 (Internacionalización, Iteración 4)

---

<a id="adr-021"></a>

# ADR-021: Monitoreo de SLOs y Frescura

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 3

## Contexto y problema
Sin medición no hay forma de demostrar que se cumplen los 5 minutos de frescura (QA-1) ni el 99,988 % de disponibilidad (QA-4). El heartbeat de la Iteración 1 detecta instancias caídas, pero no mide la experiencia real del usuario.

## Drivers de la decisión
* **CRN-7:** Observabilidad.
* **QA-1:** Frescura < 5 minutos.
* **QA-4:** Disponibilidad ≤ 5 min/mes.

## Opciones consideradas
* **Opción 1:** Solo logs.
* **Opción 2:** Métricas de infraestructura (CPU, memoria).
* **Opción 3:** Métricas de SLOs, trazas distribuidas y alertas, con el timestamp de origen en cada evento para medir la frescura de punta a punta.

## Decisión
Opción elegida: **"Opción 3"**, porque mide lo que exigen los escenarios. Cada evento lleva `sourceTimestamp` (momento del cambio en la fuente), lo que permite calcular directamente cuánto tardó en verse en el panel.

### Consecuencias
* Positivas:
  * QA-1 y QA-4 se pueden verificar con datos reales.
  * Las alertas avisan antes de que se agote el presupuesto mensual.
* Negativas:
  * Se agrega un stack de observabilidad que operar.

## Pros y contras de las opciones
* **Opción 1 (Logs):** Bueno porque ya existen. Malo porque no permiten medir tiempos de punta a punta.
* **Opción 2 (Infraestructura):** Bueno porque es estándar. Malo porque no refleja lo que ve el usuario.
* **Opción 3 (SLOs):** Bueno porque mide los escenarios directamente. Malo porque requiere instrumentar todos los servicios.

## Enlaces
* Amplía ADR-009 (Monitoreo de salud, Iteración 1)