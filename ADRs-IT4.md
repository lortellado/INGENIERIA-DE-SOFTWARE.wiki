<a id="adr-022"></a>

# ADR-022: Anti-Corruption Layer y Validación de Mensajes

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 4

## Contexto y problema
Cada aerolínea, hotel y rentadora expone su propia API con su propio formato. En la Iteración 1 se definió un wrapper general, pero no cómo se traducen los formatos ni qué pasa con los mensajes incorrectos. El escenario QA-8 exige procesar el 100 % de los mensajes válidos y rechazar y registrar el 100 % de los inválidos.

## Drivers de la decisión
* **QA-8:** Interoperabilidad con proveedores mediante APIs estándar.
* **UC9:** Obtener detalles, cambios y cancelaciones desde terceros.
* **CON-2:** Uso de APIs estándar.

## Opciones consideradas
* **Opción 1:** Que cada servicio interprete directamente el formato de cada proveedor.
* **Opción 2:** Un único adaptador genérico con reglas para todos los proveedores.
* **Opción 3:** Un adaptador por proveedor que traduce a un modelo canónico, más un validador central contra un Schema Registry.

## Decisión
Opción elegida: **"Opción 3: Anti-Corruption Layer + validación contra esquema"**, porque el formato de cada proveedor queda encerrado en su adaptador y el resto del sistema solo ve el modelo canónico. Todos los mensajes pasan por el mismo validador: los válidos se publican y los inválidos se guardan en un registro de rechazos con el motivo.

### Consecuencias
* Positivas:
  * Un cambio en la API de un proveedor solo afecta a su adaptador.
  * La medida de QA-8 se cumple en un único punto verificable.
* Negativas:
  * Hay que mantener un adaptador por proveedor.

## Pros y contras de las opciones
* **Opción 1 (Interpretación directa):** Bueno porque no agrega capas. Malo porque el formato de terceros se propaga por todo el sistema.
* **Opción 2 (Adaptador genérico):** Bueno porque es un solo componente. Malo porque cada proveedor nuevo modifica el mismo código y puede romper a los demás.
* **Opción 3 (ACL + validación):** Bueno porque aísla y controla. Malo porque suma piezas.

## Enlaces
* Detalla el wrapper de Provider Integration (ADR-001, Iteración 1)
* Relacionado con ADR-023 (Extensibilidad) y ADR-026 (Contratos)

---

<a id="adr-023"></a>

# ADR-023: Extensibilidad mediante Parsers como Plugins y Modelo de Reserva

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 4

## Contexto y problema
El enunciado pide prever la integración de nuevos medios de transporte (trenes, buses, etc.). El modelo de la Iteración 2 usa `ReservaTransporte` con un `tipoTransporte: String`, no tiene reserva de auto y deduplica solo por PNR, que no existe en hoteles. Además, el parseo de correos todavía no estaba diseñado.

## Drivers de la decisión
* **QA-9:** Incorporar un medio nuevo sin modificar los existentes.
* **UC1:** Detectar reservas en correos.
* **CRN-6:** Deduplicación de reservas.

## Opciones consideradas
* **Opción 1:** Un único parser de correos con reglas para todos los formatos y una reserva genérica con atributos clave-valor.
* **Opción 2:** Mantener el modelo de la Iteración 2 y agregar casos con condicionales.
* **Opción 3:** Parsers independientes que se registran como plugins (patrón *Strategy*) y un modelo con una `Reserva` base y un subtipo por medio (vuelo, alojamiento, auto, tren, bus).

## Decisión
Opción elegida: **"Opción 3: Plugins + subtipos de reserva"**, porque agregar un medio nuevo consiste en sumar un subtipo, un adaptador y un parser, sin tocar el código existente. La deduplicación pasa a usar `proveedor + codigoConfirmacion`, que sirve para todos los tipos.

### Consecuencias
* Positivas:
  * Cumple directamente la medida de QA-9.
  * Cada tipo de reserva valida sus propios datos.
  * `ReservaTransporte` se reemplaza por subtipos específicos.
* Negativas:
  * Hay más clases y más parsers que mantener.

## Pros y contras de las opciones
* **Opción 1 (Parser único + clave-valor):** Bueno porque es flexible. Malo porque cada formato nuevo modifica el mismo módulo y se pierde la validación por tipo.
* **Opción 2 (Condicionales):** Bueno porque no cambia el modelo. Malo porque cada medio nuevo obliga a modificar código existente.
* **Opción 3 (Plugins + subtipos):** Bueno porque se extiende sin modificar. Malo porque suma clases.

## Enlaces
* Amplía ADR-011 (Modelo de Dominio, Iteración 2)
* Relacionado con ADR-022 (Anti-Corruption Layer)

---

<a id="adr-024"></a>

# ADR-024: Seguridad de Correos: Filtro de Remitentes, Cifrado con KMS y Auditoría

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 4

## Contexto y problema
La bóveda de secretos de la Iteración 1 aísla los tokens, pero el escenario QA-6 exige más: rechazar, **registrar y notificar** el 100 % de los accesos no autorizados, con 0 correos expuestos. Además, el sistema no debería leer correos personales que no tienen relación con viajes, y el enunciado pide whitelists de remitentes (UC2).

## Drivers de la decisión
* **QA-6:** Acceso seguro y autorizado a los correos.
* **UC2:** Filtros y whitelists de remitentes.
* **CRN-4:** Protección de datos personales.
* **CON-5:** Autorización explícita del usuario.

## Opciones consideradas
* **Opción 1:** Mantener la bóveda tal cual, con una única clave de cifrado.
* **Opción 2:** Leer toda la casilla y filtrar los correos de viaje después.
* **Opción 3:** Filtrar por remitente antes de descargar, permisos OAuth solo de lectura, una clave de cifrado por token protegida por un KMS con rotación, log de auditoría inmutable, aviso al titular ante accesos anómalos y verificación de firma de las notificaciones.

## Decisión
Opción elegida: **"Opción 3"**, porque reduce lo expuesto (los correos que no son de viaje nunca se leen), limita el daño de una filtración (cada token tiene su propia clave) y cumple las tres partes de la medida de QA-6: rechazar, registrar y notificar.

### Consecuencias
* Positivas:
  * La filtración de una clave expone un solo token, no todos.
  * Cada acceso queda trazado y el usuario se entera de los intentos sospechosos.
* Negativas:
  * Más complejidad en la gestión de claves.
  * Algún correo de un remitente no reconocido podría no detectarse (se mitiga con la whitelist del usuario).

## Pros y contras de las opciones
* **Opción 1 (Bóveda actual):** Bueno porque ya existe. Malo porque una clave filtrada expone todas las casillas y no hay registro ni aviso.
* **Opción 2 (Leer todo):** Bueno porque no se pierde ninguna reserva. Malo porque expone correos personales sin relación con viajes.
* **Opción 3:** Bueno porque cumple QA-6 completo. Malo porque es más complejo.

## Enlaces
* Amplía ADR-006 (Bóveda de secretos, Iteración 1)

---

<a id="adr-025"></a>

# ADR-025: Compartir Itinerarios solo con Personas Designadas

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 4

## Contexto y problema
El enunciado pide permitir compartir itinerarios, también en redes sociales, asegurando que **solo personas específicas designadas** puedan verlos. Un link "público" no cumple esto: cualquiera que lo reciba reenviado podría ver el viaje.

## Drivers de la decisión
* **QA-7:** 100 % de los accesos de personas no designadas rechazados.
* **UC7:** Compartir itinerario.
* **CON-3:** Interoperar con redes sociales.

## Opciones consideradas
* **Opción 1:** Link público ("cualquiera con el link puede verlo").
* **Opción 2:** Link con contraseña.
* **Opción 3:** Lista de designados por viaje, con invitaciones mediante token firmado, de un solo uso y con vencimiento. Trip Query verifica la lista en cada consulta. En redes se publica solo un resumen y un link que exige iniciar sesión.

## Decisión
Opción elegida: **"Opción 3: Designados por viaje"**, porque el acceso se verifica por persona y no por quién tiene el link. Si alguien no designado abre el link, recibe un 404 (no se revela que el viaje existe) y el intento queda registrado.

### Consecuencias
* Positivas:
  * Cumple QA-7 aunque el link se reenvíe.
  * El dueño puede quitar acceso en cualquier momento.
* Negativas:
  * Quien recibe la invitación tiene que crear una cuenta o iniciar sesión.

## Pros y contras de las opciones
* **Opción 1 (Link público):** Bueno porque no tiene fricción. Malo porque viola QA-7.
* **Opción 2 (Contraseña):** Bueno porque es simple. Malo porque la contraseña también se puede reenviar.
* **Opción 3 (Designados):** Bueno porque controla por persona. Malo porque agrega un paso al invitado.

## Enlaces
* Relacionado con ADR-005 (Identity Provider) y ADR-024 (Auditoría)

---

<a id="adr-026"></a>

# ADR-026: Contratos Spec-First (OpenAPI y AsyncAPI)

* **Estado:** aceptado
* **Fecha:** 2026-10-29
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 4

## Contexto y problema
El ADR-014 planteaba documentar las APIs a partir del código (*code-first*). El enunciado pide un enfoque *spec-driven*, en el que el prototipo respete especificaciones definidas contractualmente. Con *code-first*, el contrato depende de la implementación y no se puede verificar que el código cumpla lo diseñado.

## Drivers de la decisión
* **CRN-5:** Contratos formales antes de codificar.
* **QA-8:** Interoperabilidad.
* **UC3 / UC4:** Gestión manual y panel de viajes.
* **Criterio de evaluación del TPE:** Prototipo trazable y consistente con las especificaciones.

## Opciones consideradas
* **Opción 1:** Mantener *code-first* (ADR-014).
* **Opción 2:** Documentación manual en la wiki.
* **Opción 3:** *Spec-first*: contratos `openapi.yaml` (REST) y `asyncapi.yaml` (eventos) en `/specs`, escritos antes del código y validados en cada build con *contract testing*.

## Decisión
Opción elegida: **"Opción 3: Spec-first"**, porque el contrato es la fuente de verdad: el código se implementa a partir de él y se valida automáticamente contra él. Esto da la trazabilidad que pide el enunciado entre diseño, contrato y código. Los contratos incluyen el endpoint del panel (`GET /v1/viajeros/me/viajes`) y la gestión manual de reservas, que pasa por el agregado `Viaje`.

### Consecuencias
* Positivas:
  * Se puede trabajar en paralelo (frontend y backend) a partir del mismo contrato.
  * Si el código no respeta el contrato, el build falla.
* Negativas:
  * Cualquier cambio de interfaz empieza por modificar el contrato.

## Pros y contras de las opciones
* **Opción 1 (Code-first):** Bueno porque es rápido al principio. Malo porque el contrato sigue al código y no al revés.
* **Opción 2 (Wiki):** Bueno porque es texto libre. Malo porque se desactualiza y no se puede validar.
* **Opción 3 (Spec-first):** Bueno porque garantiza trazabilidad. Malo porque exige disciplina.

## Enlaces
* **Reemplaza a ADR-014** (Iteración 2)
* Relacionado con ADR-022 (Schema Registry)

---