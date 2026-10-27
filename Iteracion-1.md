# Iteración 1: Estructura general del sistema

> **Estado:** borrador · **Método:** ADD 3.0 · **Autores:** (completar)

## Step 1: Review inputs

| Categoría | Contenido |
|---|---|
| Design purpose | Greenfield. Decisiones para construir un prototipo que demuestre la viabilidad de la arquitectura |
| Primary functionality | UC1, UC4, UC9 |
| QA primary drivers (ALTA/ALTA) | QA1, QA4, QA5, QA6, QA8 (más QA2 y QA3, por ser el camino de lectura) |
| Constraints | CON1 a CON5 |
| Concerns | CRN1 a CRN4 |

Todos los drivers entran al *design backlog* en **Not Yet Addressed**.

## Step 2: Iteration goal

**Goal:** CRN1, establecer la estructura general del sistema.

**Drivers que condicionan la estructura desde el inicio:**
- QA4 (disponibilidad: ≤ 5 min/mes) y QA5 (escalabilidad: picos y 15 M de cuentas)
- QA2 y QA3 (latencia de lectura web y móvil)
- QA1 (actualizaciones en < 5 min)
- CON1 (web y móvil), CON4 (multirregión)
- CRN2 (aislar analítica) y CRN3 (fallas de terceros)

**Fuera de esta iteración:** detalle de UC1, seguridad fina (QA6, QA7, CRN4) más allá de lo estructural, i18n, evolucionabilidad y módulo avanzado.

## Step 3: Elementos a refinar

El sistema completo (ver [Diagrama de contexto](Diagrama-de-contexto)).
Tipo de refinamiento: **decomposition** (top-down).

## Step 4: Design concepts y alternativas

| ID | Decisión | Alternativas | Elegida | Driver(s) | Por qué se descartan las otras |
|---|---|---|---|---|---|
| D1 | Estilo de back-end | Monolito · Monolito modular · Microservicios | **Servicios de grano grueso** (pocos, por responsabilidad) | QA4, QA5, CRN2, CRN3 | Monolito: la ingesta de correo (pesada, asíncrona) y la lectura (masiva, de baja latencia) escalan distinto y una falla de ingesta tumbaría la lectura. Monolito modular: mejor opción de costo, pero no aísla fallas ni escala por partes. |
| D2 | Lectura vs. escritura | CRUD único · Réplicas de lectura · **Modelo de lectura separado (CQRS liviano)** | **Modelo de lectura separado** | QA2, QA3, QA5 | CRUD único: la lectura del panel compite con la ingesta. Réplicas de lectura: no resuelven que los datos llegan por tres vías (correo, API, carga manual) y hay que unificarlos. |
| D3 | Comunicación interna | Request-response · **Eventos con broker** · Polling entre servicios | **Eventos asíncronos** (lectura: REST sincrónico) | QA1, QA5, CRN3 | Request-response: una API lenta de un tercero se propaga a todo el flujo. Polling: agrega latencia contra la cota de 5 min. |
| D4 | Analítica | Consultar la DB operativa · Réplica de lectura · **Pipeline propio hacia almacén analítico** | **Pipeline por eventos a un almacén analítico** | CRN2, UC8, QA2 | Consultar la DB operativa o su réplica degrada la latencia de los usuarios (justo lo que CRN2 prohíbe). |
| D5 | Clientes | Solo web responsive · PWA · **Web SPA + app móvil multiplataforma** | **Web SPA + app móvil** sobre la misma API | CON1, QA3, QA11 | Web responsive: limita el GPS (QA11) y el control del FCP en móvil. App nativa por plataforma: costo duplicado para un grupo chico. |
| D6 | Punto de entrada | Cada servicio expuesto · **API Gateway** | **API Gateway** único | QA6, QA7, CRN4, QA8 | Exponer servicios amplía la superficie de ataque y dispersa autenticación, límites y versionado. |
| D7 | Despliegue | Una región · Multirregión activa-activa global · **Multi-AZ por región + celdas regionales** | **Multi-AZ en cada región; usuarios asignados a su región** | QA4, QA10, CON4 | Una región: no cumple multirregión ni latencia global. Activa-activa con datos globales: consistencia compleja y difícil de sostener en un prototipo. |
| D8 | Infraestructura | Autogestionada · **Managed services del cloud** | **Managed services** (DB, broker, orquestación) | QA4, scope del TPE | Autogestionada: demasiado trabajo de operación para el tiempo del grupo. |

> ⚠️ **Costo explícito:** D1 a D3 suman complejidad (sistema distribuido, consistencia eventual). Se acepta porque QA4 y QA5 son ALTA/ALTA. Se mitiga con pocos servicios.

## Step 5: Instanciación

| Elemento | Responsabilidad | Comunicación |
|---|---|---|
| Front-end web / App móvil | Panel de viajes, GPS en móvil | HTTPS → API Gateway |
| API Gateway | Punto único de entrada: autenticación, límites, versionado | REST → servicios |
| Identity & Access | Cuentas, tokens, permisos de itinerarios compartidos | REST (validación de token) |
| Itinerary Service (escritura) | Reservas y viajes: carga manual (UC3), agrupación, archivado (UC5), fuente de verdad | Publica eventos |
| Itinerary Query Service (lectura) | Modelo de lectura del panel (UC4), réplicas escalables | Consume eventos; REST sincrónico |
| Email Ingestion Service | Sondeo y escaneo de correo (UC1), whitelists (UC2), custodia de tokens de correo | Adapters a proveedores; publica eventos |
| Provider Integration Service | Adapters a aerolíneas, hoteles, rentadoras (UC9), validación de mensajes | APIs estándar; publica eventos |
| Event Bus | Desacopla ingesta, escritura, lectura y analítica | Pub/sub asíncrono |
| Analytics Pipeline + almacén | Consultas pesadas del equipo de datos (UC8), aislado del panel | Consume eventos |
| Social Share Adapter | Compartir itinerarios en redes sociales | REST saliente |

Los **adapters** aíslan los proveedores externos (CRN3, QA8). Las interfaces detalladas se definen en la Iteración 2.

## Step 6: Vistas

### Vista C&C (preliminar)

```mermaid
flowchart LR
  WEB[Front-end web] -->|HTTPS + token| GW[API Gateway]
  MOB[App móvil] -->|HTTPS + token| GW
  GW -.->|valida token| IDN[Identity & Access]
  GW -->|commands| ITS[Itinerary Service]
  GW -->|queries| ITQ[Itinerary Query Service]
  EML[Email Ingestion] ==>|eventos| BUS{{Event Bus}}
  PRV[Provider Integration] ==>|eventos| BUS
  ITS ==>|eventos| BUS
  BUS ==>|eventos| ITS
  BUS ==>|eventos| ITQ
  BUS ==>|eventos| ANA[Analytics Pipeline]
  ANA --> DW[(Almacén analítico)]
  EML <-->|OAuth + API| MAIL[Proveedores de correo]
  PRV <-->|APIs estándar| EXT[Aerolíneas, hoteles, rentadoras]
  DATA[Equipo de datos] --> DW
```

### Vista de despliegue (preliminar)

Cada región tiene su propio conjunto de servicios en **al menos 2 zonas de disponibilidad** (réplicas del Query Service con balanceador). DB, broker e Identity corren como managed services con alta disponibilidad. Cada usuario se asigna a una región. *(Diagrama a completar.)*

### Decisiones registradas (ADRs)

- [ADR-001](ADR-001-estilo-de-backend) estilo de back-end
- [ADR-002](ADR-002-modelo-de-lectura-separado) modelo de lectura separado
- [ADR-003](ADR-003-comunicacion-por-eventos) comunicación por eventos
- [ADR-004](ADR-004-pipeline-analitico-aislado) pipeline analítico aislado
- [ADR-005](ADR-005-clientes-web-y-movil) clientes web y móvil
- [ADR-006](ADR-006-api-gateway) API Gateway
- [ADR-007](ADR-007-despliegue-multi-az-regional) despliegue multi-AZ regional
- [ADR-008](ADR-008-managed-services) managed services

## Step 7: Análisis y Design Kanban

| Not Yet Addressed | Partially Addressed | Completely Addressed |
|---|---|---|
| QA6, QA7, QA9, QA10, QA11, CRN4, UC2, UC3, UC5, UC6, UC7, UC8 | UC1, UC4, UC9, QA1, QA2, QA3, QA4, QA5, QA8, CON1, CON2, CON3, CON4, CON5, CRN2, CRN3 | CRN1 |

**Por qué parcial y no completo:** hay estructura, pero faltan tácticas y mediciones que validen las medidas de respuesta.

**Nuevas concerns generadas:**
- **CRN5:** selección de tecnologías concretas (cloud, broker, DBs, frameworks).
- **CRN6:** consistencia eventual y deduplicación de reservas que llegan por varias vías.
- **CRN7:** observabilidad para verificar los 5 min (QA1) y el uptime (QA4).
- **CRN8:** residencia de datos por región.

**Próxima iteración:** primary functionality (UC1, UC4, UC9): descomposición de elementos, modelo de dominio e interfaces.