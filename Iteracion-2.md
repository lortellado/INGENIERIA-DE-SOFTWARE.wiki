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

### Justificación Metodológica 
Una vez establecido el esqueleto macro en la Iteración 1, la arquitectura debe descender a definir las **unidades de implementación**: cómo se estructuran las clases, cómo se organizan las capas lógicas de cada servicio y cuáles son los contratos exactos de datos.

## Step 3: Elementos a refinar

En esta iteración nos enfocamos en el back-end del sistema, refinando los componentes que dan soporte a los tres casos de uso primarios (UC1, UC4 y UC9):

1. **Trip Command Service:** El servicio de escritura que encapsulará el modelo de dominio, validará reglas y unificará reservas repetidas.
2. **Trip Query Service:** El servicio de lectura que mantendrá los datos optimizados para el dashboard web y móvil.
3. **Email Ingestion Service:** El worker que procesa correos y emite eventos de reservas detectadas.
4. **Provider Integration Service:** El adaptador que se conecta con las APIs de aerolíneas y hoteles.

* **Tipo de refinamiento:** Descomposición interna en capas de software (*Layers*) y diseño del modelo conceptual de dominio.

---

## Step 4: Design concepts y alternativas

Para estructurar internamente estos servicios y dotarlos de unidades de implementación claras (clases, capas y contratos), se eligen dos conceptos de diseño fundamentales:

### 1. Conceptos de Diseño Seleccionados

| Design Concept | Tipo | Rationale Arquitectónico  |
| :--- | :--- | :--- |
| **Modelo de Dominio (Domain Model)** | Concepto de Modelado | **"No hay atajos":** Define las entidades del negocio, sus atributos y comportamientos. Establece un vocabulario común entre el negocio y el código, y sirve de base contractual para diseñar los esquemas de datos (OpenAPI y AsyncAPI). Se implementa con **entidades ricas** en el Command Service que concentran la lógica de consolidación y unificación de reservas repetidas. |
| **Arquitectura de Referencia: Service Application** | Reference Architecture | Arquitectura en capas para servicios de back-end sin interfaz de usuario propia. Descompone cada microservicio en cuatro capas lógicas de alta cohesión:<br>1. **API Layer (Controllers):** Expone endpoints REST y mapea peticiones HTTP a DTOs.<br>2. **Business Layer (Services):** Ejecuta la lógica de negocio y coordina las entidades.<br>3. **Data Access Layer (Repositories):** Encapsula las consultas a base de datos.<br>4. **Event Processors:** Módulos que producen y consumen eventos desde Kafka. |

---

### 2. Alternativas Descartadas

* **Modelo de Dominio Anémico (Anemic Domain Model / CRUD plano):**
  * *Por qué se descarta:* Si las entidades son simples bolsas de datos (*getters y setters*) y la lógica se desparrama en controllers, se vuelve casi imposible garantizar que una reserva llegada por correo (UC1) se unifique con la misma lógica que una llegada por API externa (UC9). Las entidades ricas garantizan que las reglas de negocio vivan en un solo lugar inmutable.
* **Arquitectura sin capas (código monolítico dentro de cada servicio):**
  * *Por qué se descarta:* Mezclar consultas de base de datos dentro del controlador o del consumidor de eventos destruye la testeabilidad unitaria y acopla el código a una base de datos específica, dificultando la evolución del prototipo.