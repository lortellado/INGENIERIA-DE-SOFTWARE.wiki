# Requerimientos Funcionales

Los casos de uso surgen de los requerimientos funcionales del enunciado. Usamos la misma numeración (UC1 a UC9) en todas las iteraciones de ADD.

## Criterio de prioridad

* **Alta:** forma parte de la propuesta de valor central ("único punto de verdad" de todas las reservas). Sin estos casos el producto no tiene sentido. Son la **funcionalidad primaria** que guía la Iteración 2.
* **Media:** completa la experiencia del viajero, pero el sistema funciona sin ellos.
* **Baja:** valor para el negocio o para casos puntuales, no para el uso diario del viajero.

## Resumen

| ID | Caso de uso | Actor principal | Descripción breve | Prioridad | Iteración |
|---|---|---|---|---|---|
| **UC1** | Detectar reservas en correos | Sistema (proveedor de correo) | Escanear el correo autorizado del usuario y agregar automáticamente las reservas al itinerario. | **Alta** | 2, 3, 4 |
| **UC2** | Gestionar remitentes seguros | Viajero | Definir filtros y una whitelist de remitentes de viaje. | Media | 4 |
| **UC3** | Gestionar reservas manualmente | Viajero | Agregar, modificar o eliminar reservas desde el panel. | Media | 2, 4 |
| **UC4** | Ver reservas agrupadas por viaje | Viajero | Ver en web o móvil todas las reservas organizadas por viaje. | **Alta** | 2, 3, 4 |
| **UC5** | Archivar viajes completados | Sistema (tiempo) | Al terminar un viaje, archivarlo y sacarlo de la vista principal. | Media | 4 |
| **UC6** | Resolver problemas con la agencia | Viajero | Abrir un caso con la agencia de viajes preferida. | Baja | 4 |
| **UC7** | Compartir itinerario | Viajero | Compartir un viaje con personas designadas, también desde redes sociales. | Media | 4 |
| **UC8** | Consultar analítica de viajes | Equipo de datos | Ejecutar consultas analíticas sobre tendencias, destinos y cancelaciones. | Baja | 1, 4 |
| **UC9** | Sincronizar reservas con terceros | Sistema (aerolíneas, hoteles, rentadoras) | Obtener detalles, cambios y cancelaciones por APIs estándar. | **Alta** | 2, 3, 4 |


## Ampliación 2ª entrega (Iteración 5)

> **Nota:** los casos de uso de esta sección corresponden al módulo elegido para la segunda entrega (Asistente Virtual - Chatbot). Son requerimientos nuevos que no se tuvieron en cuenta en las Iteraciones 1 a 4. No modifican UC1 a UC9 ni su priorización, y se tratan en la [Iteración 5](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Iteracion-5).

| ID       | Caso de uso                                    | Actor principal              | Descripción breve                                                          | Prioridad | Iteración |
|----------|------------------------------------------------|------------------------------|----------------------------------------------------------------------------|-----------|-----------|
| **UC10** | Consultar el estado de un viaje conversando    | Viajero                      | Preguntar al asistente por el estado de un viaje o una reserva.            | **Alta**  | 5         |
| **UC11** | Reprogramar o modificar un viaje conversando   | Viajero                      | Pedir un cambio al asistente, que lo ejecuta solo tras la confirmación.    | **Alta**  | 5         |
| **UC12** | Resolver un problema menor                     | Viajero                      | Recibir ayuda del asistente ante un problema simple (por ejemplo, una cancelación). | Media     | 5         |
| **UC13** | Derivar un caso complejo a la agencia          | Viajero; agencia de viajes   | Pasar a la agencia preferida, con el contexto de la conversación, un caso que el asistente no puede resolver. | **Alta**  | 5         |

---

## Detalle de los casos de uso

### UC1 — Detectar reservas en correos
* **Origen en el enunciado:** "Procesamiento de Correo".
* **Actor:** Sistema, a partir del proveedor de correo del usuario.
* **Precondición:** El viajero autorizó el acceso a su correo mediante OAuth (CON-5).
* **Flujo principal:**
  1. Llega un correo nuevo a la casilla del viajero.
  2. El sistema verifica que el remitente sea de viajes o esté en la whitelist.
  3. El sistema extrae los datos de la reserva.
  4. El sistema agrega la reserva al viaje que corresponda, o crea un viaje nuevo, sin duplicarla.
* **Postcondición:** La reserva aparece en el panel en menos de 5 minutos (QA-1).
* **Drivers relacionados:** QA-1, QA-6, CRN-6.

### UC2 — Gestionar remitentes seguros
* **Origen en el enunciado:** "Filtros y Whitelists".
* **Actor:** Viajero.
* **Precondición:** El viajero inició sesión y tiene el correo vinculado.
* **Flujo principal:**
  1. El viajero abre la configuración de remitentes.
  2. Agrega o quita direcciones o dominios de la whitelist.
  3. El sistema guarda la lista y la aplica a los próximos correos.
* **Postcondición:** Solo se procesan correos de remitentes conocidos o permitidos.
* **Drivers relacionados:** QA-6.

### UC3 — Gestionar reservas manualmente
* **Origen en el enunciado:** "Gestión Manual".
* **Actor:** Viajero.
* **Precondición:** El viajero inició sesión.
* **Flujo principal:**
  1. El viajero elige agregar, modificar o eliminar una reserva.
  2. Completa o edita los datos.
  3. El sistema valida los datos y actualiza el viaje, aplicando las mismas reglas de deduplicación que en la carga automática.
* **Postcondición:** El panel refleja el cambio.
* **Drivers relacionados:** CRN-6.

### UC4 — Ver reservas agrupadas por viaje
* **Origen en el enunciado:** "Ciclo de Vida del Viaje" y objetivo del sistema.
* **Actor:** Viajero.
* **Precondición:** El viajero inició sesión.
* **Flujo principal:**
  1. El viajero abre el panel desde la web o el móvil.
  2. El sistema muestra sus viajes activos con las reservas de cada uno (hoteles, autos, vuelos, trenes, buses).
* **Postcondición:** El viajero ve su información consolidada.
* **Drivers relacionados:** QA-2, QA-3, QA-4, QA-5.

### UC5 — Archivar viajes completados
* **Origen en el enunciado:** "Ciclo de Vida del Viaje".
* **Actor:** Sistema (disparado por el tiempo).
* **Precondición:** Existe un viaje cuya fecha de fin ya pasó.
* **Flujo principal:**
  1. El sistema detecta que el viaje terminó, según la zona horaria del viaje.
  2. El sistema marca el viaje como archivado.
* **Postcondición:** El viaje deja de aparecer en la vista principal, pero se puede consultar en el historial.
* **Drivers relacionados:** QA-10.

### UC6 — Resolver problemas con la agencia
* **Origen en el enunciado:** "Resolución de Problemas".
* **Actor:** Viajero; sistema externo: agencia de viajes preferida.
* **Precondición:** El viajero tiene una agencia preferida configurada.
* **Flujo principal:**
  1. El viajero informa un problema sobre una reserva.
  2. El sistema abre un caso en la agencia con el contexto del viaje.
  3. La agencia responde y el sistema muestra la respuesta al viajero.
* **Postcondición:** El caso queda registrado y vinculado al viaje.
* **Drivers relacionados:** QA-8.

### UC7 — Compartir itinerario
* **Origen en el enunciado:** atributos de calidad "Seguridad y Privacidad" e "Interoperabilidad" (redes sociales).
* **Actor:** Viajero; personas designadas.
* **Precondición:** El viajero inició sesión y es dueño del viaje.
* **Flujo principal:**
  1. El viajero invita a una o más personas por email, o comparte un link en redes sociales.
  2. La persona invitada inicia sesión y acepta la invitación.
  3. El sistema permite ver el itinerario solo a las personas designadas.
* **Flujo alternativo:** Una persona no designada abre el link; el sistema rechaza el acceso y registra el intento.
* **Postcondición:** Solo las personas designadas pueden ver el viaje.
* **Drivers relacionados:** QA-7, CON-3.

### UC8 — Consultar analítica de viajes
* **Origen en el enunciado:** "Analítica de Datos".
* **Actor:** Equipo de datos.
* **Precondición:** Los datos de viajes ya se cargaron en el almacén analítico.
* **Flujo principal:**
  1. El equipo de datos ejecuta consultas sobre tendencias, destinos o cancelaciones.
  2. El sistema responde desde el almacén analítico, sin afectar la operación.
* **Postcondición:** El equipo obtiene los resultados sin acceder a datos personales.
* **Drivers relacionados:** CRN-2, CRN-4.

### UC9 — Sincronizar reservas con terceros
* **Origen en el enunciado:** "Integración con Terceros".
* **Actor:** Sistema; sistemas externos: aerolíneas, hoteles y rentadoras.
* **Precondición:** El proveedor expone una API estándar.
* **Flujo principal:**
  1. El proveedor informa un cambio o el sistema consulta una reserva.
  2. El sistema traduce el mensaje al formato común y lo valida.
  3. El sistema actualiza la reserva en el viaje (detalle, cambio o cancelación).
* **Flujo alternativo:** El mensaje es inválido; el sistema lo rechaza y lo registra.
* **Postcondición:** El viaje refleja el estado real de la reserva en menos de 5 minutos.
* **Drivers relacionados:** QA-1, QA-8, CRN-3.


## Ampliación 2ª entrega (Iteración 5)

> **Nota:** los casos de uso de esta sección corresponden al módulo elegido para la segunda entrega (Asistente Virtual - Chatbot). Son requerimientos nuevos que no se tuvieron en cuenta en las Iteraciones 1 a 4. No modifican UC1 a UC9 ni su priorización, y se tratan en la [Iteración 5](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Iteracion-5)

### UC10 — Consultar el estado de un viaje conversando

- **Origen en el enunciado:** "Consultas de estado".
- **Actor:** Viajero.
- **Precondición:** El viajero inició sesión.
- **Flujo principal:**
  1. El viajero pregunta por el estado de un viaje o una reserva.
  2. El asistente consulta el viaje con los permisos del viajero.
  3. El asistente responde con el estado actual.
- **Postcondición:** La respuesta se basa en datos reales del viaje.
- **Drivers relacionados:** QA-12, QA-13, QA-15.

### UC11 — Reprogramar o modificar un viaje conversando

- **Origen en el enunciado:** "Reprogramaciones".
- **Actor:** Viajero.
- **Precondición:** El viajero inició sesión y es dueño del viaje.
- **Flujo principal:**
  1. El viajero pide un cambio sobre su viaje.
  2. El asistente resume el cambio y pide confirmación.
  3. El viajero confirma explícitamente.
  4. El sistema aplica el cambio y lo registra.
- **Flujo alternativo:** El viajero no confirma; no se ejecuta ningún cambio.
- **Postcondición:** El itinerario refleja el cambio y queda auditado.
- **Drivers relacionados:** QA-13, QA-14, CRN-16.

### UC12 — Resolver un problema menor

- **Origen en el enunciado:** "Problemas menores".
- **Actor:** Viajero.
- **Precondición:** El viajero inició sesión.
- **Flujo principal:**
  1. El viajero describe el problema.
  2. El asistente consulta el estado del viaje y sugiere los pasos a seguir.
  3. Si el problema queda resuelto, termina la conversación.
- **Flujo alternativo:** El asistente no puede resolverlo y pasa a UC13.
- **Postcondición:** El viajero recibe una solución o es derivado.
- **Drivers relacionados:** QA-12, CON-6, CRN-20.

### UC13 — Derivar un caso complejo a la agencia

- **Origen en el enunciado:** "Delegando a la agencia de viajes preferida únicamente aquellos casos complejos".
- **Actor:** Viajero; sistema externo: agencia de viajes preferida.
- **Precondición:** El viajero tiene una agencia preferida configurada.
- **Flujo principal:**
  1. El asistente determina que el caso es complejo.
  2. El asistente resume el contexto de la conversación.
  3. El sistema abre un caso en la agencia con ese contexto.
  4. El asistente informa al viajero y le muestra la respuesta de la agencia cuando llega.
- **Postcondición:** El caso queda registrado y vinculado al viaje.
- **Drivers relacionados:** QA-15, CON-6.

