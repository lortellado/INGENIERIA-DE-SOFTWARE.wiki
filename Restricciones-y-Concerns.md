# Restricciones y Concerns

## Restricciones (Constraints)

Condiciones impuestas por el enunciado que ninguna decisión de diseño puede violar.

| ID | Restricción | Origen en el enunciado |
|---|---|---|
| **CON-1** | Interfaz centrada en el viaje, accesible desde web y dispositivo móvil. | Objetivo del sistema |
| **CON-2** | Integración con sistemas de terceros (aerolíneas, hoteles, rentadoras) mediante APIs estándar. | Integración con Terceros |
| **CON-3** | Interoperabilidad con proveedores de correo y con redes sociales. | Interoperabilidad |
| **CON-4** | Operación global, preparada para múltiples regiones. | Usabilidad e Internacionalización |
| **CON-5** | El acceso al correo de los usuarios requiere su autorización explícita. | Seguridad y Privacidad |

## Preocupaciones Arquitectónicas (Concerns)

Temas que la arquitectura debe resolver aunque no estén pedidos como requerimiento. Algunos se identifican en el análisis inicial y otros surgen durante el diseño, como prevé ADD.

| ID | Concern | Surge en | Se resuelve en |
|---|---|---|---|
| **CRN-1** | Establecer la estructura general del sistema. | Análisis inicial | Iteración 1 |
| **CRN-2** | Aislar las consultas analíticas pesadas de la operación del panel. | Análisis inicial | Iteraciones 1 y 4 |
| **CRN-3** | Manejar fallas y latencia de las APIs de terceros y proveedores de correo. | Análisis inicial | Iteraciones 1 y 3 |
| **CRN-4** | Proteger los datos personales y las credenciales de acceso al correo. | Análisis inicial | Iteraciones 1 y 4 |
| **CRN-5** | Definir contratos formales (OpenAPI y AsyncAPI) antes de codificar. | Iteración 1 | Iteración 4 |
| **CRN-6** | Evitar reservas duplicadas cuando un mismo viaje llega por varias vías. | Iteración 1 | Iteración 2 |
| **CRN-7** | Observabilidad: poder medir la frescura (QA-1) y la disponibilidad (QA-4). | Iteración 1 | Iteración 3 |
| **CRN-10** | Estrategia de caché del modelo de lectura. | Iteración 2 | Iteración 3 |
| **CRN-11** | Reintentos y manejo de mensajes fallidos en Kafka (DLQ). | Iteración 2 | Iteración 3 |
| **CRN-12** | Publicación confiable y autocontenida de eventos entre Command y Query. | Análisis de la Iteración 2 | Iteración 3 |
| **CRN-13** | Renovación de las suscripciones push de correo. | Iteración 3 | Iteración 4 |
| **CRN-14** | Costo de la infraestructura redundante. | Iteración 3 | Iteración 4 |
| **CRN-15** | Procesamiento de correos con formatos no reconocidos. | Iteración 4 | Pendiente |

> **Nota:** Los identificadores CRN-8 y CRN-9 se usaron en borradores de la Iteración 1 y se descartaron al reorganizar los concerns. No se reutilizan para mantener la trazabilidad con el historial de la wiki.


* * *

## Ampliación 2ª entrega (Iteración 5)

> **Nota:** esta sección corresponde al módulo elegido para la segunda entrega (Asistente Virtual - Chatbot). Son restricciones y preocupaciones nuevas que **no se tuvieron en cuenta en las Iteraciones 1 a 4** y no modifican CON-1 a CON-5 ni CRN-1 a CRN-15. Se tratan en la Iteración 5. Durante el diseño de esa iteración pueden surgir nuevas preocupaciones, que se agregan a esta sección con la numeración siguiente.

### Restricciones (Constraints)

| ID        | Restricción                                                                                          | Origen en el enunciado                                              |
|-----------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| **CON-6** | El asistente delega a la agencia de viajes preferida únicamente los casos complejos.                 | Requerimientos Avanzados, Opción B (Asistente Virtual)              |

### Preocupaciones Arquitectónicas (Concerns)

| ID         | Concern                                                                                                                           | Surge en                           | Se resuelve en |
|------------|-----------------------------------------------------------------------------------------------------------------------------------|------------------------------------|----------------|
| **CRN-16** | Permitir que el asistente use las capacidades existentes (consultar y modificar viajes, abrir casos con la agencia) respetando los permisos del usuario y sin modificar los servicios existentes. | Análisis de la ampliación (2ª entrega) | Iteración 5    |
| **CRN-17** | Proteger los datos personales de viaje que se envían al motor de lenguaje, que puede ser un servicio de un tercero.               | Análisis de la ampliación (2ª entrega) | Iteración 5    |
| **CRN-18** | Contenido no confiable en los datos del viaje: los textos de reservas, correos y proveedores podrían intentar manipular al modelo. | Iteración 5 (Step 5) | Iteración 5 (mitigado) |
| **CRN-19** | Compatibilidad con las interfaces existentes: verificar los supuestos sobre Trip Command, Audit Log y Agency Integration. | Iteración 5 (Step 5) | Prototipo |
| **CRN-20** | Calidad de las respuestas y costo por consulta del motor de lenguaje. | Iteración 5 (Step 7) | Pendiente |
| **CRN-21** | Fuente de los pasos a sugerir en la resolución de problemas menores (UC12). | Iteración 5 (Step 7) | Pendiente |