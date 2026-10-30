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