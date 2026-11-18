# Utility Tree

Prioridad: (Valor para el negocio, Riesgo técnico) — H: alto, M: medio, L: bajo.

| ID | Atributo | Refinamiento | Escenario (resumen) | Valor | Riesgo | Justificación |
|---|---|---|---|---|---|---|
| QA-1 | Rendimiento | Frescura de datos | Un cambio en la fuente externa es visible en la app en < 5 min | H | H | **Valor:** es la propuesta del producto ("único punto de verdad"); información desactualizada lo vuelve inútil. **Riesgo:** exige ingesta masiva desde correo y APIs con una cota dura de tiempo. |
| QA-2 | Rendimiento | Latencia web | El panel web responde en ≤ 800 ms | H | M | **Valor:** impacta en cada visita del usuario. **Riesgo:** alcanzable con tácticas conocidas (caché, modelo de lectura optimizado). |
| QA-3 | Rendimiento | Latencia móvil | Primer despliegue de contenido móvil en < 1,4 s | H | M | **Valor:** el móvil es el canal principal del viajero en tránsito. **Riesgo:** técnicas conocidas (CDN, payload mínimo, carga progresiva). |
| QA-4 | Disponibilidad | Tolerancia a fallas | Ante la falla de un componente, el servicio continúa; ≤ 5 min/mes de inactividad no planificada | H | H | **Valor:** uso global; un viajero varado necesita acceso en cualquier momento. **Riesgo:** ≈ 99,988 % de uptime exige redundancia multi-zona y failover automático. |
| QA-5 | Escalabilidad | Picos de carga | Ante una disrupción masiva, soporta 5× la carga normal (supuesto) manteniendo ≤ 800 ms y < 5 min | H | H | **Valor:** los picos coinciden con las disrupciones, cuando más se usa el sistema. **Riesgo:** requiere autoescalado y desacople entre lectura e ingesta. |
| QA-6 | Seguridad | Acceso a correos | El 100 % de los accesos no autorizados a correos es rechazado, registrado y notificado | H | H | **Valor:** se accede a correo personal; una brecha implica riesgo legal y reputacional. **Riesgo:** gestión segura de tokens a escala y amplia superficie de ataque. |
| QA-7 | Seguridad | Itinerarios compartidos | El 100 % de los accesos de personas no designadas es rechazado y registrado | H | M | **Valor:** requerido explícitamente por el enunciado. **Riesgo:** el control de acceso por recurso es un problema conocido. |
| QA-8 | Interoperabilidad | APIs de terceros | El 100 % de los mensajes válidos de terceros se procesa y el 100 % de los inválidos se rechaza y registra | H | M | **Valor:** la integración con terceros es núcleo del negocio. **Riesgo:** APIs estándar, pero con heterogeneidad entre proveedores. |
| QA-9 | Evolucionabilidad | Nuevos medios de transporte | Se incorpora un nuevo medio agregando solo un subtipo, un adaptador y un parser, sin modificar módulos existentes ni interrumpir el servicio | H | M | **Valor:** el enunciado lo exige y define cómo crece el producto. **Riesgo:** requiere un modelo de reserva extensible, pero es un problema conocido. |
| QA-10 | Internacionalización | Operación multirregión | Usuarios de distintos países son atendidos desde su región, con su idioma, manteniendo ≤ 800 ms / 1,4 s | M | H | **Valor:** necesario para el mercado internacional, no crítico para el lanzamiento. **Riesgo:** sostener las latencias globalmente exige despliegue y replicación de datos multirregión. |
| QA-11 | Usabilidad | Capacidades nativas | El usuario ve su ubicación respecto del itinerario en ≤ 5 s usando el GPS del móvil | M | L | **Valor:** mejora la experiencia pero no es central. **Riesgo:** API nativa estándar del dispositivo. |

## Drivers seleccionados para el ADD
Escenarios (H, H), que guían las primeras iteraciones:
- **QA-1** Frescura de datos (< 5 min)
- **QA-4** Disponibilidad (≤ 5 min/mes)
- **QA-5** Escalabilidad ante picos
- **QA-6** Seguridad en el acceso a correos

Escenarios (H, M), que se abordan en iteraciones posteriores: QA-2, QA-3, QA-7, QA-8, QA-9.

Escenarios de menor prioridad: QA-10 (M, H), que se aborda en las Iteraciones 3 y 4, y QA-11 (M, L), que se aborda en la Iteración 4.

## Ampliación 2ª entrega (Iteración 5)

> **Nota:** los escenarios de esta sección corresponden al módulo elegido para la segunda entrega (Asistente Virtual - Chatbot). Son nuevos y **no modifican la priorización de QA-1 a QA-11** ni los drivers seleccionados para las Iteraciones 1 a 4. 

| ID    | Atributo        | Refinamiento                         | Escenario (resumen)                                                                                            | Valor | Riesgo | Justificación |
|-------|-----------------|--------------------------------------|----------------------------------------------------------------------------------------------------------------|-------|--------|---------------|
| QA-12 | Rendimiento     | Latencia del asistente               | El asistente responde una consulta de estado en ≤ 5 s (p95), también en picos                                  | M     | M      | **Valor:** una respuesta lenta empeora la experiencia, pero el viajero puede usar el panel. **Riesgo:** parte del tiempo depende del motor de lenguaje, que no controlamos del todo. |
| QA-13 | Seguridad       | Acceso a datos del usuario           | El 100 % de los pedidos de datos ajenos, o con instrucciones manipuladas, es rechazado y registrado            | H     | H      | **Valor:** el asistente accede a datos personales de viaje; una filtración tiene riesgo legal y reputacional. **Riesgo:** el texto del usuario puede intentar manipular al modelo, así que los permisos tienen que verificarse fuera de él. |
| QA-14 | Seguridad       | Acciones con confirmación            | El 100 % de los cambios requiere confirmación explícita previa y queda auditado                                | H     | M      | **Valor:** un cambio no deseado sobre un itinerario tiene consecuencias reales para el viajero. **Riesgo:** el patrón de confirmación es conocido, pero hay que asegurar que no dependa del modelo. |
| QA-15 | Disponibilidad  | Falla del motor de lenguaje          | Si el motor falla, el usuario ve en ≤ 5 s alternativas (agencia o panel) y el panel no se degrada              | M     | M      | **Valor:** el panel y la agencia siguen siendo alternativas, por eso la caída del asistente no detiene el servicio. **Riesgo:** hay que detectar la falla rápido y aislarla del resto del sistema. |
| QA-16 | Modificabilidad | Motor y capacidades                  | Cambiar de motor o agregar una capacidad en ≤ 3 días-persona, sin tocar otros componentes ni cortar el servicio | M     | M      | **Valor:** el mercado de motores de lenguaje cambia rápido, y no depender de uno solo reduce riesgo. **Riesgo:** requiere una interfaz estable, pero es un problema conocido. |
| QA-17 | Escalabilidad   | Uso masivo ante disrupciones         | Soporta 5× el uso normal del asistente sin degradar el panel (≤ 800 ms)                                        | H     | M      | **Valor:** las disrupciones son justo cuando más se usa el asistente, y es cuando más se necesita. **Riesgo:** se apoya en tácticas ya diseñadas (autoescalado, control de carga), pero hay que proteger el panel. |

## Drivers seleccionados para la Iteración 5

Escenarios (H, H), que guían la iteración:

- **QA-13** Seguridad en el acceso a datos del usuario

Escenarios (H, M), que se abordan a continuación:

- **QA-14** Acciones con confirmación
- **QA-17** Escalabilidad del asistente

Escenarios (M, M), que se abordan al final de la iteración: **QA-12**, **QA-15** y **QA-16**.

Las preocupaciones arquitectónicas de esta ampliación (CRN-16 a CRN-20) y la restricción CON-6 se registran en [Restricciones y Concerns](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Restricciones-y-Concerns).