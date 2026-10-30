# Análisis Inicial

Antes de iniciar el proceso ADD, analizamos los requerimientos del sistema Trotamundos para definir su alcance y obtener un conjunto priorizado de drivers. Estos drivers son la entrada de la Iteración 1.

| Artefacto | Contenido |
|---|---|
| [Diagrama de contexto](Contexto) | Límite del sistema y actores externos. |
| [Requerimientos funcionales](Requerimientos-Funcionales) | Casos de uso UC1 a UC9, priorizados. |
| [Atributos de calidad](Atributos-de-Calidad) | Escenarios de calidad QA-1 a QA-11 (fuente, estímulo, artefacto, entorno, respuesta y medida). |
| [Utility tree](Utility-Tree) | Priorización de los escenarios por valor de negocio y riesgo técnico. |
| [Restricciones y concerns](Restricciones-y-Concerns) | Restricciones CON-1 a CON-5 y preocupaciones arquitectónicas CRN. |

## Drivers resultantes

* **Funcionalidad primaria:** UC1 (correos), UC4 (panel de viajes) y UC9 (APIs de terceros).
* **Escenarios de mayor prioridad (H, H):** QA-1 (frescura), QA-4 (disponibilidad), QA-5 (escalabilidad) y QA-6 (seguridad de correos).
* **Restricciones:** CON-1 a CON-5.
* **Concern inicial:** CRN-1 (estructura general del sistema), que guía la Iteración 1.