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