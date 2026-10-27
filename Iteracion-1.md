# Iteración 1: Estructura general del sistema

> **Estado:** borrador · **Método:** ADD 3.0 · **Autores:** (completar)

## Step 1: Review inputs

| Categoría | Contenido |
|---|---|
| Design purpose | Greenfield. Decisiones para construir un prototipo que demuestre la viabilidad de la arquitectura |
| Primary functionality | UC1, UC4, UC9 |
| QA primary drivers (ALTA/ALTA) | QA1, QA4, QA5, QA6, QA8 |
| Atendidos en esta iteración | QA1, QA4, QA5, QA6 |
| Diferidos | QA2, QA3, QA8 → Iteración 2 |
| Constraints | CON1 a CON5 |
| Concerns | CRN1 a CRN4 |

Todos los drivers entran al *design backlog* en **Not Yet Addressed**.

## Step 2: Iteration goal

**Goal:** CRN1, establecer la estructura general del sistema.

**Drivers que condicionan la estructura desde el inicio:**
- QA1 (actualizaciones en < 5 min)
- QA4 (≤ 5 min/mes de inactividad) y QA5 (picos y 15 M de cuentas)
- QA6 (seguridad del acceso a correos), CRN4 (datos y credenciales) y CON5 (autorización explícita)
- CON4 (multirregión)
- CRN2 (aislar analítica) y CRN3 (fallas y latencia de terceros)

**Fuera de esta iteración:** QA2, QA3 (latencia web y móvil), QA8 (interoperabilidad), CON1 (clientes), UC1, UC4 y UC9 en detalle → Iteración 2.
**Más adelante:** QA7, QA9, QA11, módulo avanzado.

## Step 3: Elementos a refinar

El sistema completo (ver [Diagrama de contexto](Diagrama-de-contexto)).
Tipo de refinamiento: **decomposition** (top-down).

## Step 4: Design concepts y alternativas

| ADR | Concept (tipo) | Alternativas | Elegida | Drivers | Por qué se descartan las otras |
|---|---|---|---|---|---|
| 001 | Estilo de back-end (deployment pattern) | Monolito · Monolito modular · Servicios de grano grueso | **Servicios de grano grueso** (uno por responsabilidad principal) | QA1, QA4, QA5, CRN2, CRN3 | **Monolito:** la ingesta (pesada, asíncrona, depende de terceros) y la lectura (masiva, de baja latencia) escalan distinto, y una falla de ingesta tumbaría la lectura. **Monolito modular:** es la opción de menor costo, pero se despliega y escala como una unidad y no aísla fallas. |
| 002 | Separación de lectura y escritura (pattern: CQRS liviano) | CRUD único · Réplicas de lectura · Modelo de lectura separado | **Modelo de lectura separado** | QA4, QA5 | **CRUD único:** la lectura compite con la ingesta. **Réplicas de lectura:** no unifican reservas que llegan por tres vías (correo, API, carga manual). Además, si la ingesta cae, el modelo de lectura sigue sirviendo el último estado conocido (QA4). |
| 003 | Comunicación interna (pattern: publish-subscribe; tactic: manage work requests) | Request-response · Eventos con broker · Polling entre servicios | **Eventos asíncronos con broker** | QA1, QA5, CRN3 | **Request-response:** la lentitud de un tercero se propaga a todo el flujo. **Polling interno:** suma latencia contra la cota de 5 min. El broker además absorbe los picos (cola) y permite reintentos. |
| 004 | Analítica (pattern: pipeline de datos) | Consultar la DB operativa · Réplica de lectura · Pipeline de eventos a almacén analítico | **Pipeline de eventos a un almacén analítico** | CRN2, QA5 | La DB operativa o su réplica comparten recursos con los usuarios: justo lo que CRN2 prohíbe. |
| 006 | Punto de entrada (tactics de seguridad: authenticate, authorize, limit exposure) | Servicios expuestos directamente · API Gateway | **API Gateway único** | QA6, CRN4, CON5 | Exponer servicios amplía la superficie de ataque y dispersa autenticación, límites de uso y versionado. |
| 007 | Despliegue (deployment pattern + tactic: redundant spare / health monitoring) | Una región · Activa-activa global · Multi-AZ por región con usuarios asignados a una región | **Multi-AZ en cada región; cada usuario pertenece a una región** | QA4, CON4, QA10 (estructura) | **Una región:** no cumple CON4. **Activa-activa con datos globales:** consistencia difícil y poco viable para un prototipo. La asignación por región además simplifica la residencia de datos (CRN8). |
| 008 | Infraestructura (externally developed components) | Autogestionada · Managed services (DB, broker, orquestación, identidad) | **Managed services** | QA4, QA6, scope del TPE | **Autogestionada:** demasiada operación para el tiempo del grupo. Un identity provider gestionado evita construir autenticación propia (QA6). |
| 009 | Custodia de credenciales de correo (tactics: encrypt data, limit access, authorize actors, audit) | Tokens en la DB operativa · Servicio aislado con secret store cifrado | **Solo Email Ingestion accede a un secret store cifrado**; OAuth con permisos de solo lectura; tokens revocables; todo acceso auditado | QA6, CRN4, CON5 | **Tokens en la DB operativa:** cualquier servicio comprometido o consulta analítica podría llegar a ellos. |
| 010 | Estrategia de ingesta (tactics: introduce concurrency, manage work requests) | Polling periódico de todas las cuentas · Push del proveedor con polling de respaldo · Solo push | **Push-first con polling de respaldo priorizado; workers que consumen de una cola y escalan horizontalmente** | QA1, QA5, CRN3 | **Polling de todo:** ~50.000 consultas/s como cota superior, costoso y con límites de cuota de los proveedores. **Solo push:** no todos los proveedores lo soportan y las notificaciones se pierden. *El detalle se define en la Iteración 2.* |
| 005 | Clientes web y móvil | — | **Se difiere a la Iteración 2** (junto con QA2, QA3, CON1) | — | — |

> ⚠️ **Costo explícito:** ADR-001 a 003 suman complejidad (sistema distribuido, consistencia eventual, más operación). Se acepta porque QA4 y QA5 son ALTA/ALTA. Se mitiga con pocos servicios y managed services.
> ⚠️ **Riesgo a validar:** los SLA publicados de cada managed service, combinados en serie, pueden no alcanzar el 99,988 % que exige QA4. Se mitiga con degradación controlada (la lectura sigue funcionando sin ingesta) y se verifica en la Iteración 3.

## Step 5: Instanciación

| Elemento | Responsabilidad | Comunicación |
|---|---|---|
| Clientes web y móvil | Panel de viajes (se detallan en la Iteración 2) | HTTPS → API Gateway |
| API Gateway | Entrada única: autenticación, límites, versionado | REST → servicios |
| Identity Provider (gestionado) | Cuentas, tokens de sesión, permisos de itinerarios | Validación de token |
| Itinerary Service (escritura) | Fuente de verdad de reservas y viajes: carga manual, deduplicación, agrupación, archivado | Consume `ReservationDetected`; publica `ItineraryChanged` |
| Itinerary Query Service (lectura) | Modelo de lectura del panel, réplicas escalables | Consume `ItineraryChanged`; REST sincrónico |
| Email Ingestion Service | Conexión al correo (OAuth, push/polling), escaneo, whitelists, único acceso a los tokens | Publica `ReservationDetected` |
| Provider Integration Service | Adapters a aerolíneas, hoteles, rentadoras, validación de mensajes (placeholder; se detalla en It. 2) | Publica `ReservationDetected` |
| Event Bus | Desacopla ingesta, escritura, lectura y analítica; absorbe picos | Pub/sub asíncrono |
| Secret store cifrado | Guarda tokens de correo | Solo Email Ingestion |
| Analytics Pipeline + almacén | Consultas pesadas del equipo de datos, aislado del panel | Consume `ItineraryChanged` |

Los nombres de eventos son preliminares. Las interfaces y el modelo de dominio se definen en la Iteración 2.

## Step 6: Vistas

### Vista C&C (preliminar)

```mermaid
flowchart LR
  CLI["Clientes web y móvil"] -->|"HTTPS + token"| GW["API Gateway"]
  GW -.->|"valida token"| IDP["Identity Provider gestionado"]
  GW -->|"commands"| ITS["Itinerary Service"]
  GW -->|"queries"| ITQ["Itinerary Query Service"]
  EML["Email Ingestion"] ==>|"ReservationDetected"| BUS{{"Event Bus"}}
  PRV["Provider Integration"] ==>|"ReservationDetected"| BUS
  BUS ==>|"ReservationDetected"| ITS
  ITS ==>|"ItineraryChanged"| BUS
  BUS ==>|"ItineraryChanged"| ITQ
  BUS ==>|"ItineraryChanged"| ANA["Analytics Pipeline"]
  ITS --> WDB[("DB de escritura")]
  ITQ --> RDB[("DB de lectura")]
  ANA --> DW[("Almacén analítico")]
  DATA["Equipo de datos"] --> DW
  EML -->|"lee tokens"| VAULT[("Secret store cifrado")]
  EML <-->|"OAuth, push y polling"| MAIL["Proveedores de correo"]
  PRV <-->|"APIs estándar"| EXT["Aerolíneas, hoteles, rentadoras"]
```

**Leyenda:** línea simple = síncrono · línea gruesa = evento asíncrono · punteada = validación de token.

### Vista de despliegue (preliminar)

```mermaid
flowchart TB
  U["Usuarios"] --> DNS["DNS global con health checks"]
  DNS --> GWA
  DNS --> GWB
  subgraph RA["Región A"]
    GWA["API Gateway + balanceador"]
    subgraph AZA1["AZ 1"]
      SA1["Itinerary, Query xN, Email Ingestion, Provider Integration"]
    end
    subgraph AZA2["AZ 2"]
      SA2["Itinerary, Query xN, Email Ingestion, Provider Integration"]
    end
    MSA[("DB, Event Bus y Secret store gestionados, multi-AZ")]
    GWA --> SA1
    GWA --> SA2
    SA1 --> MSA
    SA2 --> MSA
  end
  subgraph RB["Región B (misma estructura)"]
    GWB["API Gateway + balanceador"]
    MSB[("Servicios y datos de la región B")]
    GWB --> MSB
  end
```

Cada usuario pertenece a una región. Los datos personales y los tokens permanecen en la región del usuario (CRN8).

### Decisiones registradas (ADRs)

- [ADR-001](ADR-001-estilo-de-backend) estilo de back-end
- [ADR-002](ADR-002-modelo-de-lectura-separado) modelo de lectura separado
- [ADR-003](ADR-003-comunicacion-por-eventos) comunicación por eventos
- [ADR-004](ADR-004-pipeline-analitico-aislado) pipeline analítico aislado
- [ADR-006](ADR-006-api-gateway) API Gateway
- [ADR-007](ADR-007-despliegue-multi-az-regional) despliegue multi-AZ regional
- [ADR-008](ADR-008-managed-services) managed services
- [ADR-009](ADR-009-custodia-de-credenciales-de-correo) custodia de credenciales de correo
- [ADR-010](ADR-010-estrategia-de-ingesta) estrategia de ingesta
- ADR-005 (clientes web y móvil): se toma en la [Iteración 2](Iteracion-2)

## Step 7: Análisis y Design Kanban

**¿Se cumplió el goal?** Sí: hay una estructura de elementos, vías de comunicación y despliegue que sostiene los drivers de la iteración. No se verificaron aún las medidas de respuesta (faltan tácticas finas y pruebas).

| Not Yet Addressed | Partially Addressed | Completely Addressed |
|---|---|---|
| UC1 a UC9, QA2, QA3, QA7, QA8, QA9, QA11, CON1 | QA1, QA4, QA5, QA6, QA10, CON2, CON3, CON4, CON5, CRN2, CRN3, CRN4 | CRN1 |

**Nuevas concerns generadas:**
- **CRN5:** selección de tecnologías concretas (cloud, broker, DBs, frameworks).
- **CRN6:** consistencia eventual, idempotencia y deduplicación de reservas que llegan por varias vías.
- **CRN7:** observabilidad para verificar los 5 min (QA1) y la disponibilidad (QA4).
- **CRN8:** residencia de datos por región.
- **CRN9:** estrategia de ingesta a escala (push vs. polling, cuotas de los proveedores).

**Próxima iteración:** primary functionality (UC1, UC4, UC9), clientes (ADR-005), QA2, QA3 y QA8: descomposición de elementos, modelo de dominio e interfaces.