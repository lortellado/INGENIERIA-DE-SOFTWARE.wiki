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