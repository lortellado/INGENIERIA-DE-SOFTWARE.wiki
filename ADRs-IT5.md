# ADR-031: LLM con Herramientas Cerradas y Escalamiento por Reglas

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

El asistente tiene que entender consultas en lenguaje libre (UC10 a UC12) y, al mismo tiempo, no puede acceder a datos ajenos ni hacer cambios por su cuenta (QA-13). Además, el enunciado pide derivar a la agencia solo los casos complejos (CON-6), y ese criterio tiene que poder verificarse.

## Drivers de la decisión

- **UC10, UC11, UC12:** Consultar, modificar y resolver problemas conversando.
- **QA-13:** Acceso solo a los datos del usuario autenticado.
- **CON-6:** Solo los casos complejos se derivan a la agencia.
- **UC13:** Derivar un caso a la agencia con el contexto.
- **UC12 y CRN-20:** Sugerir pasos ante problemas menores sin inventar procedimientos.

## Opciones consideradas

- **Opción 1:** Intenciones y reglas, sin modelo de lenguaje.
- **Opción 2:** Modelo de lenguaje con acceso libre a los datos y a las APIs, que además decide cuándo derivar.
- **Opción 3:** Modelo de lenguaje con un conjunto cerrado de herramientas, y reglas determinísticas para decidir la derivación.

## Decisión

Opción elegida: **"Opción 3: LLM con herramientas cerradas y escalamiento por reglas"**, porque el modelo entiende el lenguaje pero solo puede pedir cuatro operaciones: `consultar_viajes`, `consultar_viaje`, `proponer_cambio` y `solicitar_derivacion`. La derivación la decide el sistema, y no el modelo, cuando se cumple alguna de estas reglas: el pedido está fuera de las capacidades del asistente, hubo intentos fallidos repetidos (dos seguidos, *supuesto*), el usuario pide hablar con una persona, o el cambio involucra reservas de terceros. Para los problemas menores (UC12), el asistente solo sugiere pasos tomados de un conjunto cerrado de guías mantenido por el equipo y entregadas al modelo como contexto. Si ninguna guía aplica, se deriva.

### Consecuencias

- Positivas:
  
  - El modelo no puede hacer nada fuera de las herramientas definidas.
  - El criterio de derivación es verificable y auditable.
- Negativas:
  
  - El asistente es menos flexible que un modelo sin restricciones.
  - Las respuestas del modelo siguen siendo no determinísticas: se limita lo que puede *hacer*, no lo que *dice*.
  - Hay que redactar y mantener las guías.

## Pros y contras de las opciones

### Opción 1 (Intenciones y reglas)

- Bueno, porque es predecible y fácil de probar.
- Malo, porque cada frase nueva exige mantenimiento y no cubre bien el lenguaje libre.

### Opción 2 (LLM con acceso libre)

- Bueno, porque es el más flexible.
- Malo, porque un texto manipulado podría pedir datos ajenos o invocar cualquier operación, y la derivación no sería verificable.

### Opción 3 (Herramientas cerradas)

- Bueno, porque combina lenguaje libre con control sobre lo que se puede hacer.
- Malo, porque suma una capa de herramientas y reglas para mantener.

## Enlaces

- Se apoya en ADR-027 (Integración con la agencia, Iteración 4)
- Relacionado con ADR-032 (Identidad), ADR-033 (Confirmación) y ADR-035 (Datos al motor)

* * *

# ADR-032: Identidad del Usuario Propagada a los Servicios Existentes

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

El asistente actúa en nombre del usuario sobre sus viajes. Si el modelo pudiera elegir a nombre de quién se hace cada consulta, un texto manipulado podría pedir los datos de otra persona (QA-13). Además, el asistente tiene que usar los servicios existentes sin cambiarlos (CRN-16).

## Drivers de la decisión

- **QA-13:** Acceso solo a los datos del usuario autenticado.
- **CRN-16:** Usar las capacidades existentes respetando los permisos del usuario.

## Opciones consideradas

- **Opción 1:** El asistente usa credenciales propias de servicio con permisos amplios.
- **Opción 2:** El asistente llama a los servicios directamente, sin pasar por el API Gateway.
- **Opción 3:** El asistente invoca a los servicios a través del API Gateway, con el token (JWT) del usuario.

## Decisión

Opción elegida: **"Opción 3: Token del usuario a través del API Gateway"**, porque cada llamada tiene exactamente los permisos del usuario y pasa por los mismos controles que cualquier cliente (autenticación, límite de pedidos). El usuario y el viaje salen del token y de la sesión: **ninguna herramienta recibe el identificador del usuario como parámetro**. El asistente no guarda tokens: usa el de cada pedido.

### Consecuencias

- Positivas:
  
  - Si se manipula al modelo, solo puede acceder a lo que el usuario ya puede ver.
  - No se agregan credenciales de alto privilegio.
- Negativas:
  
  - Depende de que Trip Query y Trip Command verifiquen que el viaje pertenece al usuario a partir del token. Para Trip Query lo cubre el ADR-025. Para Trip Command es un supuesto que se valida con el prototipo (ver CRN-19).

## Pros y contras de las opciones

### Opción 1 (Credenciales de servicio)

- Bueno, porque es simple de implementar.
- Malo, porque un modelo manipulado accedería a datos de cualquier usuario.

### Opción 2 (Llamadas directas)

- Bueno, porque evita un salto de red.
- Malo, porque crea un camino sin los controles del Gateway.

### Opción 3 (Token del usuario por el Gateway)

- Bueno, porque aplica el principio de mínimo privilegio y reutiliza los controles existentes.
- Malo, porque el asistente queda sujeto a la duración de los tokens, que son de corta vida (ADR-005).

## Enlaces

- Se apoya en ADR-004 (API Gateway), ADR-005 (Identity Provider) y ADR-025 (Control de acceso por viaje)
- Relacionado con ADR-031 y ADR-033

* * *

# ADR-033: Confirmación de Acciones en Dos Pasos Controlada por el Sistema

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

Reprogramar o modificar un viaje desde una conversación (UC11) cambia datos reales del usuario. Un cambio no deseado, o uno provocado por un texto manipulado, tiene consecuencias (QA-14). Si la confirmación la interpreta el modelo, un mensaje malicioso puede simular un "sí".

## Drivers de la decisión

- **QA-14:** El 100 % de los cambios requiere confirmación explícita previa y queda auditado.
- **QA-13:** El acceso y las acciones se verifican fuera del modelo.

## Opciones consideradas

- **Opción 1:** Ejecutar el cambio directamente, sin confirmación.
- **Opción 2:** Pedir la confirmación en lenguaje natural y que el modelo interprete la respuesta.
- **Opción 3:** Confirmación en dos pasos controlada por el sistema: el modelo solo propone, y el cambio se ejecuta únicamente cuando el usuario confirma con una acción explícita de la interfaz.

## Decisión

Opción elegida: **"Opción 3: Confirmación en dos pasos controlada por el sistema"**, porque `proponer_cambio` no modifica nada: crea una acción pendiente con un resumen que genera el sistema, y emite un token de confirmación de un solo uso, atado al contenido del cambio y con vencimiento (5 minutos, *supuesto*). El cambio se ejecuta solo si el usuario autenticado, dueño de la acción, la confirma con un botón de la interfaz. Se registran el pedido, la confirmación y el resultado en el Audit Log.

### Consecuencias

- Positivas:
  
  - Ningún cambio se aplica por un texto, sin importar cómo esté redactado.
  - Cada cambio deja un registro completo.
- Negativas:
  
  - El usuario tiene un paso más.
  - Hay que guardar acciones pendientes con vencimiento (en el Conversation Store, ADR-036).

## Pros y contras de las opciones

### Opción 1 (Sin confirmación)

- Bueno, porque no agrega fricción.
- Malo, porque viola QA-14.

### Opción 2 (Confirmación interpretada por el modelo)

- Bueno, porque es natural en una conversación.
- Malo, porque un texto manipulado puede simular la confirmación.

### Opción 3 (Dos pasos controlados por el sistema)

- Bueno, porque la confirmación no depende del modelo.
- Malo, porque agrega un paso y un botón en los clientes.

## Enlaces

- Se apoya en ADR-024 (Auditoría de accesos, Iteración 4)
- Relacionado con ADR-031, ADR-032 y ADR-036

* * *

# ADR-034: Adaptador del Motor de Lenguaje con Interfaz Estable y Fallback

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

El asistente depende de un motor de lenguaje externo que puede tardar, fallar o cambiar de proveedor. Si el asistente se acopla a un proveedor, cambiarlo obliga a modificarlo (QA-16), y una caída del motor dejaría al usuario sin respuesta (QA-15).

## Drivers de la decisión

- **QA-15:** Si falla el motor, el usuario recibe alternativas y el panel no se degrada.
- **QA-16:** Cambiar de motor sin tocar el resto del sistema.
- **QA-12:** Respuesta del asistente dentro del tiempo esperado.

## Opciones consideradas

- **Opción 1:** Usar directamente el SDK de un proveedor.
- **Opción 2:** Interfaz propia con adaptadores, pero sin tratamiento de fallas.
- **Opción 3:** Interfaz propia con un adaptador por proveedor, timeout, corte de circuito y fallback.

## Decisión

Opción elegida: **"Opción 3: Language Model Port con adaptadores y fallback"**, porque el asistente habla con el motor mediante una interfaz propia (`generar(contexto, herramientasDisponibles)`): cambiar de proveedor es escribir un adaptador. Cada llamada tiene un tiempo máximo de espera (valor inicial a calibrar con el prototipo), y si el motor falla o demora se abre un corte de circuito. Mientras está abierto, el asistente responde de inmediato con alternativas: contactar a la agencia o usar el panel.

### Consecuencias

- Positivas:
  
  - Cambiar de motor no requiere modificar Trip Query, Trip Command, el Gateway ni Agency Integration.
  - La caída del motor no afecta al panel de viajes.
- Negativas:
  
  - Hay que mantener un adaptador por proveedor.
  - Los proveedores no son idénticos: la interfaz común puede no aprovechar capacidades propias de cada uno.

## Pros y contras de las opciones

### Opción 1 (SDK del proveedor)

- Bueno, porque es lo más rápido de empezar.
- Malo, porque acopla el asistente al proveedor.

### Opción 2 (Interfaz sin tratamiento de fallas)

- Bueno, porque aísla al proveedor.
- Malo, porque una caída del motor deja al usuario sin respuesta.

### Opción 3 (Interfaz, adaptadores y fallback)

- Bueno, porque cumple QA-15 y QA-16.
- Malo, porque suma una capa y lógica de resiliencia.

## Enlaces

- Aplica el mismo enfoque que ADR-017 (Resiliencia ante proveedores externos, Iteración 3)
- Relacionado con ADR-031 y ADR-035

* * *

# ADR-035: Minimización de Datos Enviados al Motor de Lenguaje

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

Para responder, el motor de lenguaje recibe datos de viaje del usuario. Si el motor es un servicio de un tercero, esos datos personales salen del sistema (CRN-17). El motor no necesita saber quién es el viajero para responder preguntas sobre un itinerario.

## Drivers de la decisión

- **CRN-17:** Proteger los datos personales enviados al motor de lenguaje.
- **QA-13:** No exponer datos del usuario más allá de lo necesario.

## Opciones consideradas

- **Opción 1:** Enviar el viaje completo, con todos los datos personales.
- **Opción 2:** Alojar un modelo propio dentro del sistema, sin enviar datos a terceros.
- **Opción 3:** Enviar solo los datos de viaje necesarios para la consulta, sin identificadores personales directos, y elegir un proveedor que no retenga ni entrene con esos datos.

## Decisión

Opción elegida: **"Opción 3: Minimización de datos y criterio de selección del proveedor"**, porque el Data Minimizer prepara cada consulta con solo lo necesario (fechas, destinos, estado de las reservas) y sin nombre, email ni documento. El proveedor se elige con el criterio de que no retenga ni entrene con los datos enviados.

### Consecuencias

- Positivas:
  
  - Se reduce lo que se expone a un tercero, y una filtración en el proveedor revela menos.
- Negativas:
  
  - El texto libre que escribe el usuario puede contener datos personales y llega igual al proveedor.
  - El criterio de no retención depende de las condiciones del proveedor, que hay que verificar.

## Pros y contras de las opciones

### Opción 1 (Viaje completo)

- Bueno, porque es lo más simple.
- Malo, porque expone al tercero datos personales innecesarios.

### Opción 2 (Modelo propio)

- Bueno, porque los datos no salen del sistema.
- Malo, porque exige operar y escalar un modelo, algo desproporcionado para el alcance de esta iteración.

### Opción 3 (Minimización)

- Bueno, porque reduce la exposición sin operar un modelo propio.
- Malo, porque no elimina el riesgo por completo.

## Enlaces

- Relacionado con ADR-028 (Anonimización de datos analíticos, Iteración 4) y ADR-034
- Se registra CRN-18 (contenido no confiable en los datos del viaje) como preocupación relacionada

* * *

# ADR-036: Assistant Service sin Estado, Conversación en Almacén Propio y Escalado Independiente

- **Estado:** aceptado
- **Fecha:** 2026-11-18
- **Decisores:** Equipo de Arquitectura Trotamundos
- **Iteración ADD:** Iteración 5

## Contexto y problema

Ante una disrupción masiva, muchos viajeros hablan con el asistente a la vez, justo cuando el panel también recibe más carga. Si el asistente comparte capacidad con el panel, una ráfaga de consultas puede degradarlo (QA-17). Además, el historial de la conversación y las acciones pendientes tienen que guardarse en un lugar que el usuario no pueda alterar.

## Drivers de la decisión

- **QA-17:** Soportar 5 veces el uso normal del asistente sin degradar el panel.
- **QA-12:** Mantener la respuesta del asistente.
- **QA-13:** El historial no puede ser manipulado desde el cliente.

## Opciones consideradas

- **Opción 1:** Guardar el estado de la conversación en el cliente.
- **Opción 2:** Desplegar y escalar el asistente junto con los servicios del panel.
- **Opción 3:** Assistant Service sin estado, con la conversación en un almacén propio con vencimiento, escalado independiente y prioridad del panel.

## Decisión

Opción elegida: **"Opción 3: Servicio sin estado, almacén propio y escalado independiente"**, porque el historial y las acciones pendientes se guardan en el Conversation Store, un almacén clave-valor con vencimiento (24 horas, *supuesto*), separado de la caché de Trip Query y particionado por `traveler_id` como en el ADR-019. El Assistant Service escala por su cuenta, con un límite de pedidos por usuario, y si falta capacidad el panel tiene prioridad sobre el asistente.

### Consecuencias

- Positivas:
  
  - Una ráfaga de consultas al asistente no le quita recursos al panel.
  - El usuario no puede alterar el historial.
- Negativas:
  
  - Se agrega un almacén que guarda datos personales, por lo que su retención debe ser corta.
  - El asistente puede limitarse en un pico extremo para proteger el panel.

## Pros y contras de las opciones

### Opción 1 (Estado en el cliente)

- Bueno, porque es simple y no requiere almacén.
- Malo, porque el cliente puede alterar el historial e inyectar mensajes falsos.

### Opción 2 (Mismo despliegue que el panel)

- Bueno, porque no agrega infraestructura.
- Malo, porque el asistente y el panel compiten por los mismos recursos.

### Opción 3 (Independiente, con almacén propio)

- Bueno, porque aísla la carga y protege el historial.
- Malo, porque suma un almacén y un servicio más para operar.

## Enlaces

- Se apoya en ADR-008 (Redundancia activa) y ADR-019 (Autoescalado, particionado y control de carga, Iteración 3)
- Relacionado con ADR-033