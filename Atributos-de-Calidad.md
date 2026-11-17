## Atributos de Calidad (QA)
Cualidades sistémicas que la arquitectura debe garantizar.

- **Rendimiento:** Actualizaciones de viaje visibles en < 5 minutos desde la fuente externa. Tiempos de respuesta: Web < 800 ms, Móvil < 1.4 s.
- **Disponibilidad:** Tolerancia máxima de 5 minutos de inactividad no planificada al mes. Uso global y accesible en todo momento.
- **Escalabilidad:** Soportar 15 millones de cuentas, 2 millones de activos semanales y picos dramáticos.
- **Interoperabilidad:** Integración fluida con aerolíneas/hoteles vía APIs estándar, proveedores de correo y redes sociales.
- **Seguridad y Privacidad:** Acceso autorizado a correos y control de visibilidad al compartir itinerarios.
- **Evolucionabilidad y Mantenibilidad:** Preparado para integrar nuevos medios de transporte en el futuro y garantizar trazabilidad arquitectónica.
- **Usabilidad:** Uso de capacidades nativas (GPS).
- **Internacionalización:** Soporte multiregión.

---

## Escenarios de Calidad (SEI)

Cada escenario se identifica como QA-1 a QA-11 y se prioriza en el [Utility Tree](Utility-Tree).

### QA-1: Rendimiento (frescura de las actualizaciones)
- **Fuente del Estímulo:** Sistema externo (por ejemplo, una aerolínea).
- **Estímulo:** Se genera un cambio en una reserva (por ejemplo, una cancelación de vuelo).
- **Artefacto:** Subsistema que obtiene y procesa las actualizaciones externas.
- **Entorno:** Operación normal y también durante un pico de carga.
- **Respuesta:** El sistema detecta el cambio, lo procesa y lo muestra en el itinerario del viajero.
- **Medida de Respuesta:** La actualización es visible en la aplicación en menos de 5 minutos desde que se generó en la fuente externa.

### QA-2: Rendimiento (respuesta web ≤ 800 ms)
- **Fuente:** Usuario.
- **Estímulo:** Un viajero solicita su panel de viajes.
- **Artefacto:** El subsistema que controla las reservas.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema le muestra al usuario sus reservas.
- **Medida:** Visible en, a lo sumo, 800 ms.

### QA-3: Rendimiento (primer despliegue móvil < 1,4 s)
- **Fuente:** Usuario.
- **Estímulo:** El usuario quiere ingresar a la aplicación desde el teléfono.
- **Artefacto:** El subsistema que se encarga de mostrar la interfaz.
- **Entorno:** Operación normal y en pico de carga.
- **Respuesta:** El sistema muestra la interfaz de usuario.
- **Medida:** El primer despliegue de contenido (*First Contentful Paint*) ocurre en menos de 1,4 segundos.

### QA-4: Disponibilidad (≤ 5 min/mes de inactividad)
- **Fuente:** Interna (infraestructura, falla de un servidor) o externa (caída de un proveedor).
- **Estímulo:** Ocurre una falla en un componente.
- **Artefacto:** El sistema.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema detecta la falla, y los usuarios siguen siendo atendidos desde componentes sin interrupción visible.
- **Medida:** Inactividad no planificada acumulada <= 5 minutos por mes.

### QA-5: Escalabilidad (picos de carga)
- **Fuente:** Los viajeros (2 millones de usuarios activos semanales) y los sistemas externos que envían actualizaciones.
- **Estímulo:** La carga sube de golpe por una disrupción climática masiva, y muchos viajeros consultan sus reservas y llegan muchas actualizaciones a la vez.
- **Artefacto:** El sistema completo.
- **Entorno:** Pico de carga, con la base de 15 millones de cuentas.
- **Respuesta:** El sistema agrega capacidad automáticamente y mantiene el servicio sin degradarlo.
- **Medida:** Soporta 5 veces la carga normal (supuesto: el enunciado no fija el valor), manteniendo la respuesta web ≤ 800 ms y las actualizaciones visibles en menos de 5 minutos.

### QA-6: Seguridad (acceso a los correos)
- **Fuente:** Un atacante externo, o un usuario que intenta acceder a la casilla de otro.
- **Estímulo:** Intenta leer los correos de una cuenta sin la autorización del titular.
- **Artefacto:** El subsistema de integración con proveedores de correo (y las credenciales o tokens que guarda).
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema verifica la autorización del titular, deniega el acceso, y registra y notifica el intento.
- **Medida:** El 100% de los accesos no autorizados es rechazado, con 0 correos expuestos.

### QA-7: Seguridad (itinerarios compartidos)
- **Fuente:** Una persona no designada (con o sin cuenta).
- **Estímulo:** Intenta ver un itinerario compartido con otras personas.
- **Artefacto:** El subsistema que controla el acceso a los itinerarios compartidos.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema verifica que la persona esté designada, deniega la visualización y registra el intento.
- **Medida:** El 100% de los intentos de personas no designadas es rechazado, no se expone ningún dato del itinerario.

### QA-8: Interoperabilidad (APIs de terceros)
- **Fuente:** Un sistema externo (por ejemplo, una aerolínea) que envía una actualización por su API estándar.
- **Estímulo:** Llega un mensaje con el detalle de una reserva (cambio o cancelación).
- **Artefacto:** El subsistema de integración con terceros.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema interpreta el mensaje y lo incorpora. Si es inválido, lo rechaza y lo registra.
- **Medida:** 100% de los mensajes válidos procesados correctamente, y 100% de los inválidos rechazados y registrados.

### QA-9: Evolucionabilidad (nuevos medios de transporte)
- **Fuente:** Interna, expansión del sistema.
- **Estímulo:** Se agregan nuevos medios de transporte.
- **Artefacto:** El subsistema encargado de integrar los distintos medios de transporte.
- **Entorno:** Tiempo de desarrollo, con el sistema en producción.
- **Respuesta:** Se incorpora el nuevo medio sin modificar los existentes, se prueba y se despliega.
- **Medida:** El nuevo medio se incorpora agregando solo un subtipo de reserva, un adaptador y un parser, sin modificar los módulos existentes, y se despliega sin interrumpir el servicio.

### QA-10: Internacionalización (operación multirregión)
- **Fuente:** Nuevos usuarios ubicados en distintas partes del mundo.
- **Estímulo:** Usan el sistema desde sus países.
- **Artefacto:** El sistema completo.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El sistema verifica que cada usuario es atendido desde su región con su idioma y sus formatos.
- **Medida:** Se mantienen los tiempos de <= 800 ms para web y 1.4 s para móvil.

### QA-11: Usabilidad (GPS)
- **Fuente:** Usuario.
- **Estímulo:** Quiere ver su ubicación respecto de un punto de su itinerario (por ejemplo, cómo llegar al hotel).
- **Artefacto:** La aplicación móvil.
- **Entorno:** Operación normal, en un dispositivo con GPS.
- **Respuesta:** La aplicación solicita el permiso, obtiene la ubicación y muestra la información en el contexto del viaje.
- **Medida:** La ubicación se obtiene en 5 segundos o menos y se muestra en el mapa del itinerario con, a lo sumo, 2 interacciones del usuario.

* * *

## Ampliación 2ª entrega (Iteración 5)

> **Nota:** los escenarios de esta sección corresponden al módulo elegido para la segunda entrega (Asistente Virtual - Chatbot). Son requerimientos nuevos que no se tuvieron en cuenta en las Iteraciones 1 a 4 y no modifican QA-1 a QA-11. Se priorizan en el [Utility Tree](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Utility-Tree) y se tratan en la Iteración 5. El enunciado no fija valores numéricos para el asistente, por lo tanto las medidas marcadas como *supuesto* son suposiciones del grupo.

### QA-12: Rendimiento (respuesta del asistente)

- **Fuente:** Viajero.
- **Estímulo:** Envía al asistente una consulta sobre el estado de su viaje.
- **Artefacto:** Asistente virtual, incluyendo la consulta al viaje y al motor de lenguaje.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El asistente consulta el viaje del viajero y le responde con el estado actual.
- **Medida:** La respuesta completa llega en 5 segundos o menos en el p95 de las consultas (supuesto).

### QA-13: Seguridad (acceso a los datos del usuario)

- **Fuente:** Un usuario malicioso, o un viajero que intenta ver datos ajenos.
- **Estímulo:** Pide datos de un viaje que no es suyo, o incluye en su mensaje instrucciones para que el asistente ignore sus restricciones.
- **Artefacto:** Asistente virtual y las APIs que invoca.
- **Entorno:** Operación normal.
- **Respuesta:** El sistema verifica la identidad y los permisos del usuario fuera del motor de lenguaje, deniega el acceso y registra el intento.
- **Medida:** El 100 % de los pedidos sobre datos ajenos es rechazado, con 0 datos de otros usuarios expuestos.

### QA-14: Seguridad (acciones con confirmación)

- **Fuente:** Viajero, o un texto manipulado que simula un pedido del viajero.
- **Estímulo:** Se pide modificar o reprogramar un viaje desde la conversación.
- **Artefacto:** Asistente virtual y Trip Command.
- **Entorno:** Operación normal.
- **Respuesta:** El sistema presenta un resumen del cambio y lo aplica solo después de la confirmación explícita del viajero. Registra el pedido, la confirmación y el resultado.
- **Medida:** El 100 % de los cambios se aplica con confirmación explícita previa, y el 100 % queda registrado en la auditoría.

### QA-15: Disponibilidad (falla del motor de lenguaje)

- **Fuente:** Interna (falla o lentitud del motor) o externa (caída del proveedor).
- **Estímulo:** El motor de lenguaje deja de responder o supera el tiempo máximo.
- **Artefacto:** Asistente virtual.
- **Entorno:** Operación normal y pico de carga.
- **Respuesta:** El asistente informa la falla y ofrece alternativas: derivar el caso a la agencia o usar el panel. El resto del sistema no se ve afectado.
- **Medida:** La alternativa es visible en 5 segundos o menos (supuesto), y el panel mantiene su tiempo de respuesta de QA-2 sin degradación.

### QA-16: Modificabilidad (motor de lenguaje y capacidades)

- **Fuente:** Equipo de desarrollo.
- **Estímulo:** Se cambia el proveedor del motor de lenguaje o se agrega una capacidad nueva al asistente.
- **Artefacto:** Asistente virtual.
- **Entorno:** Tiempo de desarrollo, con el sistema en producción.
- **Respuesta:** El cambio se realiza detrás de una interfaz estable, se prueba y se despliega.
- **Medida:** Se completa en 3 días o menos (supuesto), sin modificar Trip Query, Trip Command, API Gateway ni Agency Integration, y sin interrumpir el servicio.

### QA-17: Escalabilidad (uso masivo del asistente)

- **Fuente:** Los viajeros afectados por una disrupción masiva.
- **Estímulo:** Muchos viajeros consultan al asistente a la vez.
- **Artefacto:** Asistente virtual y su infraestructura.
- **Entorno:** Pico de carga.
- **Respuesta:** El asistente agrega capacidad y controla la carga sin afectar al panel de viajes.
- **Medida:** Soporta 5 veces el uso normal del asistente (supuesto), y el panel mantiene una respuesta de 800 ms o menos.