<a id="adr-001"></a>

# ADR-001: Descomposición del Back-end en Microservicios Independientes

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Trotamundos tiene dos trabajos muy distintos: mostrar itinerarios rápido a millones de usuarios y procesar reservas que llegan de correos y APIs de terceros, que pueden ser lentas o fallar. Si todo corre en un mismo proceso, una falla en la ingesta (por ejemplo, una aerolínea que no responde) puede dejar sin servicio a todos los usuarios.

## Drivers de la decisión
* **QA-4:** Máximo 5 minutos de inactividad no planificada por mes.
* **QA-5:** Escalar de forma independiente la ingesta y la consulta ante picos.
* **CRN-1:** Establecer la estructura general del sistema.
* **CRN-3:** Aislar las fallas de los proveedores externos.

## Opciones consideradas
* **Opción 1:** Monolito tradicional.
* **Opción 2:** Monolito modular.
* **Opción 3:** Microservicios independientes, separados por responsabilidad de negocio.

## Decisión
Opción elegida: **"Opción 3: Microservicios independientes"**, porque cada servicio corre en su propio proceso: si uno falla o se satura, los demás siguen funcionando (QA-4), y cada uno escala según su propia carga (QA-5).

### Consecuencias
* Positivas:
  * Una falla en la ingesta no afecta la consulta de itinerarios.
  * Los servicios de ingesta pueden escalar en un pico sin escalar todo el sistema.
* Negativas:
  * Mayor complejidad operativa: más despliegues, monitoreo y comunicación por red.

## Pros y contras de las opciones
* **Opción 1 (Monolito):** Bueno porque es simple de desarrollar y desplegar. Malo porque es un punto único de falla y obliga a escalar todo junto.
* **Opción 2 (Monolito modular):** Bueno porque ordena el código en módulos con poca sobrecarga operativa. Malo porque comparte proceso y memoria: una saturación en un módulo afecta a todos.
* **Opción 3 (Microservicios):** Bueno porque aísla fallas y permite escalar por separado. Malo porque exige operar un sistema distribuido.

## Enlaces
* Relacionado con ADR-002 (CQRS) y ADR-003 (Bus de eventos)
* Detallado por ADR-012 (Arquitectura interna de cada servicio, Iteración 2)

---

<a id="adr-002"></a>

# ADR-002: Separación de Escritura y Lectura (CQRS)

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
La escritura (consolidar reservas que llegan de muchas fuentes, validar reglas, evitar duplicados) es pesada y variable. La lectura (mostrar el panel) es masiva y tiene que responder en menos de 800 ms. Si comparten el mismo modelo y la misma base, las escrituras masivas durante un pico frenan las lecturas.

## Drivers de la decisión
* **QA-2 / QA-3:** Respuesta del panel < 800 ms en web y < 1,4 s en móvil.
* **QA-4:** La lectura tiene que seguir funcionando aunque falle la escritura.
* **QA-1:** Las actualizaciones tienen que verse en menos de 5 minutos.

## Opciones consideradas
* **Opción 1:** Un único modelo y una única base para leer y escribir.
* **Opción 2:** Un único modelo con réplicas de lectura de la misma base.
* **Opción 3:** CQRS: un servicio de escritura (Trip Command) y otro de lectura (Trip Query), cada uno con su propio modelo de datos.

## Decisión
Opción elegida: **"Opción 3: CQRS"**, porque el modelo de lectura guarda el itinerario ya armado y responde sin competir con las escrituras (QA-2, QA-3). Además, si la escritura falla, la lectura sigue funcionando (QA-4).

### Consecuencias
* Positivas:
  * La lectura se optimiza por separado y escala de forma independiente.
  * Una falla en la escritura no interrumpe la consulta del panel.
* Negativas:
  * Consistencia eventual: un cambio tarda unos segundos en verse. Es aceptable porque QA-1 tolera hasta 5 minutos.

## Pros y contras de las opciones
* **Opción 1 (Modelo único):** Bueno porque es simple y siempre consistente. Malo porque lecturas y escrituras compiten por los mismos recursos.
* **Opción 2 (Réplicas de lectura):** Bueno porque separa parte de la carga. Malo porque el modelo sigue siendo relacional normalizado, con *JOINs* costosos para armar el itinerario.
* **Opción 3 (CQRS):** Bueno porque cada lado se optimiza para su función. Malo porque requiere sincronizar ambos modelos.

## Enlaces
* Relacionado con ADR-003 (Bus de eventos, que sincroniza ambos modelos)
* Detallado por ADR-013 (Persistencia políglota, Iteración 2)

---

<a id="adr-003"></a>

# ADR-003: Comunicación Asíncrona mediante Bus de Eventos Publish-Subscribe (Kafka)

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Los servicios de ingesta, el de escritura, el de lectura y el de analítica tienen que intercambiar información. Si se llaman directamente entre sí, una demora en uno bloquea a todos los que esperan su respuesta. Además, ante una disrupción climática llegan miles de actualizaciones a la vez.

## Drivers de la decisión
* **QA-1:** Actualizaciones visibles en menos de 5 minutos.
* **QA-5:** Absorber picos de carga.
* **CRN-3:** Tolerar la lentitud y las caídas de terceros.

## Opciones consideradas
* **Opción 1:** Llamadas síncronas REST o gRPC entre servicios.
* **Opción 2:** Colas punto a punto (un emisor, un receptor).
* **Opción 3:** Bus de eventos publish-subscribe persistente (Apache Kafka).

## Decisión
Opción elegida: **"Opción 3: Bus de eventos publish-subscribe con Kafka"**, porque los servicios publican eventos (`ReservationDetected`, `TripUpdated`) sin esperar respuesta. El bus guarda los mensajes y funciona como colchón ante picos (QA-5). Además, varios consumidores (escritura, lectura, analítica) pueden recibir el mismo evento sin que el emisor los conozca.

### Consecuencias
* Positivas:
  * Si un servicio está caído, los eventos lo esperan en el bus y no se pierden.
  * Agregar un consumidor nuevo (por ejemplo, analítica) no requiere modificar a los emisores.
* Negativas:
  * Hay que operar un cluster de Kafka.
  * Los consumidores tienen que tolerar mensajes duplicados (se resuelve en ADR-017, Iteración 3).

## Pros y contras de las opciones
* **Opción 1 (REST síncrono):** Bueno porque es simple y conocido. Malo porque genera fallas en cascada cuando un servicio tarda.
* **Opción 2 (Colas punto a punto):** Bueno porque desacopla en el tiempo. Malo porque cada mensaje lo recibe un solo consumidor: no sirve para que lectura y analítica reciban el mismo evento.
* **Opción 3 (Kafka pub-sub):** Bueno porque desacopla, persiste y admite muchos consumidores. Malo porque suma infraestructura.

## Enlaces
* Relacionado con ADR-001 (Microservicios) y ADR-002 (CQRS)
* Ampliado por ADR-016 y ADR-017 (Outbox, idempotencia y DLQ, Iteración 3)

---

<a id="adr-004"></a>

# ADR-004: API Gateway como Único Punto de Entrada

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Los clientes web y móvil acceden desde internet, una red no confiable. Si cada microservicio se expone directamente, cada uno tiene que resolver por su cuenta la seguridad, el control de tráfico y el cifrado, y la superficie de ataque crece con cada servicio nuevo.

## Drivers de la decisión
* **QA-6:** Acceso seguro y autorizado.
* **CON-1:** Acceso desde web y móvil.
* **CRN-4:** Protección de datos personales.
* **QA-4:** Retirar del tráfico las instancias que fallan.

## Opciones consideradas
* **Opción 1:** Exponer cada microservicio directamente a internet.
* **Opción 2:** Solo un balanceador de carga delante de los servicios.
* **Opción 3:** API Gateway como único punto de entrada.

## Decisión
Opción elegida: **"Opción 3: API Gateway"**, porque centraliza en un solo lugar el cifrado TLS, la validación de tokens, el límite de pedidos y el ruteo. Los microservicios quedan en una red privada, sin acceso directo desde internet.

### Consecuencias
* Positivas:
  * Los servicios internos no son accesibles desde afuera (*Limit exposure*).
  * Las políticas de seguridad y de tráfico se aplican igual para todos.
* Negativas:
  * El Gateway pasa a ser un componente crítico: tiene que estar replicado para no ser un punto único de falla (ver ADR-008).

## Pros y contras de las opciones
* **Opción 1 (Exposición directa):** Bueno porque no agrega saltos de red. Malo porque multiplica la superficie de ataque y duplica la lógica de seguridad.
* **Opción 2 (Solo balanceador):** Bueno porque reparte la carga. Malo porque no valida tokens ni limita pedidos.
* **Opción 3 (API Gateway):** Bueno porque centraliza seguridad y control de tráfico. Malo porque suma un componente a operar y replicar.

## Enlaces
* Relacionado con ADR-005 (Identity Provider) y ADR-010 (Clientes, Iteración 2)

---

<a id="adr-005"></a>

# ADR-005: Identity Provider con Tokens JWT

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Cada pedido de los clientes tiene que identificar al usuario. Con 2 millones de usuarios activos y varios servicios, guardar sesiones en el servidor obliga a que todos los servicios consulten un almacén compartido en cada pedido.

## Drivers de la decisión
* **QA-6:** Solo usuarios autenticados acceden a sus datos.
* **QA-5:** La autenticación no puede ser un cuello de botella.
* **CON-1:** El mismo mecanismo tiene que servir para web y móvil.

## Opciones consideradas
* **Opción 1:** Sesiones guardadas en el servidor.
* **Opción 2:** Cada servicio autentica al usuario por su cuenta.
* **Opción 3:** Un Identity Provider dedicado que emite tokens JWT firmados.

## Decisión
Opción elegida: **"Opción 3: Identity Provider con JWT"**, porque el token firmado contiene la identidad del usuario y el Gateway lo valida sin consultar a nadie más, lo que escala sin un almacén compartido de sesiones.

### Consecuencias
* Positivas:
  * La validación es local y rápida.
  * Web y móvil usan el mismo mecanismo.
* Negativas:
  * Un token emitido no se puede invalidar al instante: se usan tokens de corta duración.

## Pros y contras de las opciones
* **Opción 1 (Sesiones):** Bueno porque se pueden revocar al instante. Malo porque requiere un almacén compartido consultado en cada pedido.
* **Opción 2 (Autenticación por servicio):** Bueno porque no depende de un componente central. Malo porque duplica lógica sensible en cada servicio.
* **Opción 3 (JWT):** Bueno porque escala y centraliza la emisión. Malo porque la revocación inmediata es más difícil.

## Enlaces
* Relacionado con ADR-004 (API Gateway)

---

<a id="adr-006"></a>

# ADR-006: Bóveda de Secretos y OAuth para el Acceso a Correos

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Para leer los correos de reservas, el sistema necesita acceder a las casillas de los usuarios. Son datos personales muy sensibles: una filtración de credenciales expondría el correo de millones de personas.

## Drivers de la decisión
* **QA-6:** 100 % de los accesos no autorizados rechazados y 0 correos expuestos.
* **CON-5:** El acceso al correo requiere autorización explícita del usuario.
* **CRN-4:** Custodia de credenciales.

## Opciones consideradas
* **Opción 1:** Pedir al usuario su contraseña de correo y guardarla.
* **Opción 2:** Usar OAuth y guardar los tokens en la base de datos general.
* **Opción 3:** Usar OAuth y guardar los tokens cifrados en una bóveda de secretos dedicada, accesible solo por Email Ingestion.

## Decisión
Opción elegida: **"Opción 3: OAuth + bóveda de secretos aislada"**, porque el usuario autoriza explícitamente (CON-5), el sistema nunca conoce su contraseña y los tokens quedan cifrados en un único lugar al que solo accede el servicio que los necesita.

### Consecuencias
* Positivas:
  * Si se compromete otro servicio, los tokens no quedan expuestos.
  * El usuario puede revocar el permiso desde su proveedor de correo.
* Negativas:
  * Suma un componente más que proteger y mantener disponible.

## Pros y contras de las opciones
* **Opción 1 (Contraseña):** Bueno porque funciona con cualquier proveedor. Malo porque da acceso total a la cuenta y viola CON-5.
* **Opción 2 (Tokens en la base general):** Bueno porque es simple. Malo porque cualquier servicio con acceso a la base podría leerlos.
* **Opción 3 (Bóveda aislada):** Bueno porque limita el acceso al mínimo necesario. Malo porque agrega infraestructura.

## Enlaces
* Ampliado por ADR-024 (Cifrado con KMS, auditoría y filtro de remitentes, Iteración 4)

---

<a id="adr-007"></a>

# ADR-007: Pipeline Analítico Desacoplado

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
El equipo de datos necesita ejecutar consultas pesadas (tendencias, destinos, cancelaciones). Si esas consultas corren sobre las bases que usan los viajeros, compiten por CPU, memoria y bloqueos, y degradan el panel.

## Drivers de la decisión
* **CRN-2:** Aislar las consultas analíticas de la operación del panel.
* **QA-2 / QA-3:** La latencia del panel no puede verse afectada.
* **UC8:** Consultas analíticas del equipo de datos.

## Opciones consideradas
* **Opción 1:** Que el equipo de datos consulte las bases de producción.
* **Opción 2:** Copias nocturnas (ETL) de la base de escritura a un almacén analítico.
* **Opción 3:** Un servicio (Analytics Ingestion) que consume los eventos del bus y los carga en un almacén analítico separado.

## Decisión
Opción elegida: **"Opción 3: Pipeline analítico alimentado por eventos"**, porque el almacén analítico recibe los cambios casi en tiempo real sin tocar las bases de los usuarios. Las consultas pesadas no compiten con el panel.

### Consecuencias
* Positivas:
  * Analítica y operación quedan totalmente aisladas.
  * Los datos analíticos están actualizados en minutos, no en un día.
* Negativas:
  * Se mantiene una copia más de los datos.

## Pros y contras de las opciones
* **Opción 1 (Consultar producción):** Bueno porque no duplica datos. Malo porque degrada el panel justo cuando hay consultas pesadas.
* **Opción 2 (ETL nocturno):** Bueno porque aísla la carga. Malo porque los datos quedan desactualizados hasta un día y la extracción carga la base de escritura.
* **Opción 3 (Por eventos):** Bueno porque aísla y mantiene los datos frescos. Malo porque agrega un servicio.

## Enlaces
* Relacionado con ADR-003 (Bus de eventos)
* Ampliado por ADR-028 (Anonimización, Iteración 4)

---

<a id="adr-008"></a>

# ADR-008: Redundancia Activa en Múltiples Zonas de Disponibilidad

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Con un presupuesto de 5 minutos de caída por mes, no se puede depender de una sola instancia de cada servicio ni de un solo centro de datos. Si una máquina o una zona falla, otra tiene que responder de inmediato.

## Drivers de la decisión
* **QA-4:** Máximo 5 minutos de inactividad no planificada por mes.
* **QA-5:** Atender picos de carga.

## Opciones consideradas
* **Opción 1:** Una sola instancia por servicio.
* **Opción 2:** Redundancia pasiva: una instancia de respaldo que se activa cuando falla la principal.
* **Opción 3:** Redundancia activa: varias instancias atendiendo al mismo tiempo, repartidas en distintas zonas de disponibilidad.

## Decisión
Opción elegida: **"Opción 3: Redundancia activa Multi-AZ"**, porque si una instancia o una zona falla, las demás ya están atendiendo y no hay tiempo de arranque. Además, las mismas instancias reparten la carga en los picos.

### Consecuencias
* Positivas:
  * La falla de una instancia o de una zona no interrumpe el servicio.
  * Las réplicas también suman capacidad.
* Negativas:
  * Mayor costo de infraestructura.

## Pros y contras de las opciones
* **Opción 1 (Instancia única):** Bueno por su bajo costo. Malo porque cualquier falla deja el servicio caído.
* **Opción 2 (Redundancia pasiva):** Bueno porque es más barata. Malo porque el respaldo tarda en tomar el control.
* **Opción 3 (Redundancia activa):** Bueno porque la recuperación es inmediata. Malo porque cuesta más.

## Enlaces
* Relacionado con ADR-009 (Monitoreo de salud)
* Ampliado por ADR-018 y ADR-020 (Replicación de datos y multirregión, Iteración 3)

---

<a id="adr-009"></a>

# ADR-009: Monitoreo de Salud de Instancias (Heartbeat)

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Tener réplicas (ADR-008) no alcanza si el tráfico sigue llegando a una instancia que falló. Hay que detectar las fallas rápido y sacar del ruteo a las instancias que no responden.

## Drivers de la decisión
* **QA-4:** Máximo 5 minutos de inactividad no planificada por mes.

## Opciones consideradas
* **Opción 1:** Detección manual a partir de reclamos o revisión de logs.
* **Opción 2:** Que los clientes reintenten cuando un pedido falla.
* **Opción 3:** Chequeo periódico de salud (heartbeat) por parte del Gateway y del orquestador, que retiran del ruteo las instancias que no responden.

## Decisión
Opción elegida: **"Opción 3: Heartbeat y retiro automático del servicio"**, porque detecta la falla en segundos y redirige el tráfico sin intervención humana. Es la única opción compatible con el presupuesto de 5 minutos por mes.

### Consecuencias
* Positivas:
  * Las instancias que fallan dejan de recibir tráfico en segundos.
  * El orquestador las reemplaza automáticamente.
* Negativas:
  * Hay que ajustar bien los umbrales para no retirar instancias sanas por una demora momentánea.

## Pros y contras de las opciones
* **Opción 1 (Manual):** Bueno porque no requiere herramientas. Malo porque la detección tarda minutos u horas.
* **Opción 2 (Reintentos del cliente):** Bueno como complemento. Malo porque el tráfico sigue yendo a la instancia rota.
* **Opción 3 (Heartbeat):** Bueno porque es automático y rápido. Malo porque requiere configuración cuidadosa.

## Enlaces
* Relacionado con ADR-008 (Redundancia activa)
* Ampliado por ADR-021 (Monitoreo de SLOs, Iteración 3)