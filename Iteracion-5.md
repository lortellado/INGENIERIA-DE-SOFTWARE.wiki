# Iteración 5 — Módulo avanzado: Asistente Virtual (2ª entrega)

> **Nota:** esta iteración corresponde a la segunda entrega y **no modifica** las Iteraciones 1 a 4 ni sus ADRs (ADR-001 a ADR-030). Cuando una decisión nueva afecta a una anterior, se resuelve con un ADR nuevo que la extiende, sin editar el original.

## Step 1: Review inputs

### 1. Contexto Metodológico

- **Contexto:** extensión de un diseño ya existente (Iteraciones 1 a 4) con un módulo nuevo, el asistente virtual.
- **Propósito del Diseño (Design Purpose):** diseñar la incorporación del asistente virtual a la arquitectura existente, reutilizando sus capacidades sin modificarlas.

---

### 2. Tabla Resumen de Entradas al Backlog

| Categoría | Detalle |
|---|---|
| **Design Purpose** | Extender la arquitectura con el asistente virtual y un prototipo funcional |
| **Primary Functionality** | UC10, UC11, UC13 |
| **Secondary Functionality** | UC12 |
| **QA Scenarios (Primary Drivers)** | QA-13 (H, H), QA-14 (H, M), QA-17 (H, M) |
| **QA Scenarios (Secondary Drivers)** | QA-12 (M, M), QA-15 (M, M), QA-16 (M, M) |
| **Constraints** | Nueva: CON-6. Vigentes que afectan al asistente: CON-1, CON-4 |
| **Concerns** | Nuevas: CRN-16, CRN-17. Vigente relacionada: CRN-4 |

---

### 3. Detalle de los Requerimientos de la Iteración

Los casos de uso, los escenarios y las preocupaciones están definidos en las páginas de análisis inicial, en sus secciones "Ampliación 2ª entrega":

- Casos de uso: [Requerimientos Funcionales](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Requerimientos-Funcionales) (UC10 a UC13).
- Escenarios de calidad: [Atributos de Calidad](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Atributos-de-Calidad) (QA-12 a QA-17) y su priorización en el [Utility Tree](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Utility-Tree).
- Restricciones y preocupaciones: [Restricciones y Concerns](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/wiki/Restricciones-y-Concerns) (CON-6, CRN-16, CRN-17).

#### Resumen de los drivers

| ID | Driver | Prioridad |
|---|---|---|
| UC10 | Consultar el estado de un viaje conversando | Alta (primario) |
| UC11 | Reprogramar o modificar un viaje conversando | Alta (primario) |
| UC12 | Resolver un problema menor | Media (secundario) |
| UC13 | Derivar un caso complejo a la agencia | Alta (primario) |
| QA-13 | Seguridad: acceso a datos del usuario | (H, H) |
| QA-14 | Seguridad: acciones con confirmación | (H, M) |
| QA-17 | Escalabilidad del asistente | (H, M) |
| QA-12 | Rendimiento del asistente | (M, M) |
| QA-15 | Disponibilidad ante falla del motor de lenguaje | (M, M) |
| QA-16 | Modificabilidad (motor y capacidades) | (M, M) |
| CON-6 | Se delegan a la agencia solo los casos complejos | Restricción |
| CRN-16 | Usar las capacidades existentes respetando los permisos del usuario | Concern |
| CRN-17 | Proteger los datos enviados al motor de lenguaje | Concern |

#### Arquitectura existente que se reutiliza (no se modifica)

| Elemento | Definido en | Para qué lo usa el asistente |
|---|---|---|
| API Gateway e Identity Provider | Iteración 1 (ADR-004, ADR-005) | Autenticar al usuario y exponer el asistente |
| Trip Query | Iteraciones 1 y 2 | Consultar el estado de un viaje (UC10) |
| Trip Command | Iteraciones 1, 2 y 4 | Aplicar un cambio confirmado (UC11) |
| Agency Integration | Iteración 4 (ADR-027) | Derivar casos a la agencia (UC13) |
| Audit Log | Iteración 4 (ADR-024) | Registrar acciones del asistente |

---

### 4. Estado del Design Backlog

El 100 % de los elementos de la tabla de drivers ingresa al *design backlog* en la columna **Not Yet Addressed**. El resto del backlog (UC1 a UC9, QA-1 a QA-11) conserva el estado que quedó al final de la Iteración 4 y no se vuelve a abordar.