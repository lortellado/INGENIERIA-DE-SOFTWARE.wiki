## Step 1: Review inputs

### 1. Contexto Metodológico

* **Contexto:** Greenfield en dominio maduro (siguiendo el roadmap de Cervantes & Kazman, Cap. 4).
* **Propósito del Diseño (Design Purpose):** Diseñar la arquitectura base del sistema "Trotamundos" y sentar los cimientos técnicos para un prototipo ejecutable bajo el enfoque *Spec-driven development* que demuestre su viabilidad técnica.

---

### 2. Tabla Resumen de Entradas al Backlog

| Categoría | Detalle |
|---|---|
| **Design Purpose** | Greenfield: decisiones para construir la arquitectura macro y el prototipo ejecutable |
| **Primary Functionality** | UC1, UC4, UC9 (identificados como críticos en el análisis inicial) |
| **Secondary Functionality** | UC2, UC3, UC5, UC6, UC7, UC8 |
| **QA Scenarios (Primary Drivers)** | QA-1 (H, H), QA-4 (H, H), QA-5 (H, H), QA-6 (H, H) |
| **QA Scenarios (Secondary Drivers)** | QA-2 (H, M), QA-3 (H, M), QA-7 (H, M), QA-8 (H, M), QA-9 (H, M), QA-10 (M, H), QA-11 (M, L) |
| **Constraints** | Todas: CON-1, CON-2, CON-3, CON-4, CON-5 |
| **Concerns** | Todas: CRN-1, CRN-2, CRN-3, CRN-4 |

---

### 3. Detalle de los Requerimientos del Sistema

#### Funcionalidad (Casos de Uso)

* **UC1 - Sondear y escanear correos:** Detección automática de reservas en casillas personales de usuarios.
* **UC2 - Filtrar remitentes:** Gestión de listas de remitentes seguros (whitelists).
* **UC3 - Gestión manual de reservas:** Alta, modificación y baja manual de reservas en el panel.
* **UC4 - Visualizar reservas agrupadas por viaje:** Presentación unificada del itinerario centrado en el viaje.
* **UC5 - Archivar viajes completados:** Limpieza y archivado automático del panel tras finalizar el viaje.
* **UC6 - Integración con agencia preferida:** Soporte y resolución rápida de problemas mediante agencia.
* **UC7 - Compartir itinerarios:** Compartir viajes exclusivamente con personas designadas.
* **UC8 - Consultar analíticas de viajes:** Consultas analíticas complejas por parte del equipo de datos.
* **UC9 - Integración con terceros por API:** Obtención de detalles, cambios y cancelaciones desde aerolíneas, hoteles y transportes.

#### Atributos de Calidad (Utility Tree)

* **QA-1 [Rendimiento] (H, H):** Actualizaciones externas reflejadas en la app en < 5 minutos.
* **QA-2 [Rendimiento] (H, M):** Latencia de respuesta del panel web ≤ 800 ms.
* **QA-3 [Rendimiento] (H, M):** Primer despliegue de contenido móvil (FCP) < 1,4 s.
* **QA-4 [Disponibilidad] (H, H):** Uptime con máximo de 5 minutos/mes de inactividad no planificada (≈ 99,988 %).
* **QA-5 [Escalabilidad] (H, H):** 15 M de cuentas, 2 M WAU y picos de 5× ante disrupciones climáticas.
* **QA-6 [Seguridad] (H, H):** 100 % de accesos no autorizados a correos rechazados; 0 credenciales expuestas.
* **QA-7 [Seguridad] (H, M):** 100 % de accesos no autorizados a itinerarios compartidos rechazados.
* **QA-8 [Interoperabilidad] (H, M):** 100 % de mensajes válidos de APIs estándar procesados correctamente.
* **QA-9 [Evolucionabilidad] (H, M):** Incorporación de nuevos medios de transporte sin afectar los existentes.
* **QA-10 [Internacionalización] (M, H):** Operación multirregión manteniendo latencias locales.
* **QA-11 [Usabilidad] (M, L):** Interacción con el GPS del dispositivo móvil en el contexto del viaje.

#### Restricciones (Constraints)

* **CON-1:** Interfaz centrada en el viaje, accesible vía web y dispositivo móvil.
* **CON-2:** Uso de APIs estándar para integrarse con sistemas de terceros.
* **CON-3:** Interoperabilidad con proveedores de correo y redes sociales.
* **CON-4:** Operación global multirregión.
* **CON-5:** El acceso al correo de los usuarios requiere su autorización explícita.

#### Preocupaciones Arquitectónicas (Architectural Concerns)

* **CRN-1:** Establecer la estructura general del sistema.
* **CRN-2:** Aislar consultas analíticas pesadas de la operación del panel.
* **CRN-3:** Resiliencia ante fallas y latencia de APIs externas.
* **CRN-4:** Protección y custodia de datos personales y credenciales de acceso.

---

### 4. Estado del Design Backlog

El 100 % de los elementos anteriores ingresa al *design backlog* en la columna **Not Yet Addressed**.