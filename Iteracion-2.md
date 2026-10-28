## Step 1: Review inputs

En esta segunda iteración partimos del estado del *Design Kanban* obtenido al final de la Iteración 1:

| Categoría | Detalle en esta Iteración |
| :--- | :--- |
| **Design Purpose** | Diseñar el modelo de dominio y las interfaces internas y externas necesarias para implementar el prototipo ejecutable (MVP) de la funcionalidad primaria. |
| **Primary Functionality** | **UC1:** Sondear y escanear correos para agregar reservas automáticamente.<br>**UC4:** Visualizar reservas agrupadas por viaje.<br>**UC9:** Obtener detalles, cambios y cancelaciones desde terceros vía API estándar. |
| **QA Scenarios a considerar** | **QA-1:** Frescura de datos < 5 min.<br>**QA-2 / QA-3:** Latencia web < 800 ms y móvil < 1,4 s.<br>**QA-8:** Interoperabilidad estricta con mensajes de terceros. |
| **Constraints aplicadas** | **CON-1:** Acceso mediante web y móvil.<br>**CON-2:** Uso de APIs estándar para integración de terceros. |
| **Concerns a resolver** | **CRN-5:** Especificación formal de contratos *Spec-driven* (OpenAPI / AsyncAPI).<br>**CRN-6:** Lógica para unificar reservas repetidas (evitar duplicados entre correo y APIs). |

---

## Step 2: Iteration goal

* **Iteration Goal:** **Definir las estructuras de software internas, el modelo de dominio y los contratos de interfaz que soportan la funcionalidad primaria (UC1, UC4 y UC9).**

### Justificación Metodológica (Kazman Cap. 4 / Filmina 32)
Una vez establecido el esqueleto macro en la Iteración 1, la arquitectura debe descender a definir las **unidades de implementación**: cómo se estructuran las clases, cómo se organizan las capas lógicas de cada servicio y cuáles son los contratos exactos de datos.

Sin un **Modelo de Dominio** sólido y formalizado (*Spec-driven*), el código del prototipo terminaría siendo caótico, desorganizado y sin trazabilidad con los requerimientos.