# Índice de ADRs

Registro de todas las decisiones de arquitectura del sistema Trotamundos, en formato MADR. Cada ADR indica los drivers que atiende y se enlaza con las decisiones relacionadas de otras iteraciones.

| ADR | Título | Iteración | Estado |
|---|---|---|---|
| [ADR-001](ADRs-IT1#adr-001) | Descomposición del back-end en microservicios | 1 | Aceptado |
| [ADR-002](ADRs-IT1#adr-002) | Separación de escritura y lectura (CQRS) | 1 | Aceptado |
| [ADR-003](ADRs-IT1#adr-003) | Bus de eventos publish-subscribe (Kafka) | 1 | Aceptado |
| [ADR-004](ADRs-IT1#adr-004) | API Gateway como único punto de entrada | 1 | Aceptado |
| [ADR-005](ADRs-IT1#adr-005) | Identity Provider con tokens JWT | 1 | Aceptado |
| [ADR-006](ADRs-IT1#adr-006) | Bóveda de secretos y OAuth para correos | 1 | Aceptado |
| [ADR-007](ADRs-IT1#adr-007) | Pipeline analítico desacoplado | 1 | Aceptado |
| [ADR-008](ADRs-IT1#adr-008) | Redundancia activa multi-AZ | 1 | Aceptado |
| [ADR-009](ADRs-IT1#adr-009) | Monitoreo de salud de instancias | 1 | Aceptado |
| [ADR-010](ADRs-IT2#adr-010) | Clientes web (SPA) y móvil | 2 | Aceptado |
| [ADR-011](ADRs-IT2#adr-011) | Modelo de dominio rico con `Viaje` como raíz | 2 | Aceptado |
| [ADR-012](ADRs-IT2#adr-012) | Arquitectura de referencia Service Application | 2 | Aceptado |
| [ADR-013](ADRs-IT2#adr-013) | Persistencia políglota | 2 | Aceptado |
| [ADR-014](ADRs-IT2#adr-014) | Documentación de APIs *code-first* | 2 | Reemplazado por ADR-026 |
| [ADR-015](ADRs-IT3#adr-015) | Ingesta de correos por notificaciones push | 3 | Aceptado |
| [ADR-016](ADRs-IT3#adr-016) | Transactional Outbox y eventos autocontenidos | 3 | Aceptado |
| [ADR-017](ADRs-IT3#adr-017) | Resiliencia de mensajería y ante proveedores | 3 | Aceptado |
| [ADR-018](ADRs-IT3#adr-018) | Replicación, failover y degradación controlada | 3 | Aceptado |
| [ADR-019](ADRs-IT3#adr-019) | Autoescalado, particionado, control de carga y caché | 3 | Aceptado |
| [ADR-020](ADRs-IT3#adr-020) | Multirregión activo-activo con región home | 3 | Aceptado |
| [ADR-021](ADRs-IT3#adr-021) | Monitoreo de SLOs y frescura | 3 | Aceptado |
| [ADR-022](ADRs-IT4#adr-022) | Anti-Corruption Layer y validación de mensajes | 4 | Aceptado |
| [ADR-023](ADRs-IT4#adr-023) | Parsers como plugins y modelo de reserva extensible | 4 | Aceptado |
| [ADR-024](ADRs-IT4#adr-024) | Seguridad de correos: filtro, cifrado y auditoría | 4 | Aceptado |
| [ADR-025](ADRs-IT4#adr-025) | Compartir itinerarios con designados | 4 | Aceptado |
| [ADR-026](ADRs-IT4#adr-026) | Contratos *spec-first* (OpenAPI y AsyncAPI) | 4 | Aceptado |
| [ADR-027](ADRs-IT4#adr-027) | Integración con agencia y tareas programadas | 4 | Aceptado |
| [ADR-028](ADRs-IT4#adr-028) | Anonimización de datos analíticos | 4 | Aceptado |
| [ADR-029](ADRs-IT4#adr-029) | Internacionalización y GPS | 4 | Aceptado |
| [ADR-030](ADRs-IT4#adr-030) | Escalado programado | 4 | Aceptado |

Plantilla utilizada: [ADR-000](ADR-000-Plantilla).

## Ampliación 2ª entrega (Iteración 5)

> Los ADR-001 a ADR-030 no se modifican.

| ADR | Título | Iteración | Estado |
|---|---|---|---|
| [ADR-031](ADRs-IT5#adr-031-llm-con-herramientas-cerradas-y-escalamiento-por-reglas) | LLM con herramientas cerradas y escalamiento por reglas | 5 | Aceptado |
| [ADR-032](ADRs-IT5#adr-032-identidad-del-usuario-propagada-a-los-servicios-existentes) | Identidad del usuario propagada a los servicios existentes | 5 | Aceptado |
| [ADR-033](ADRs-IT5#adr-033-confirmaci%C3%B3n-de-acciones-en-dos-pasos-controlada-por-el-sistema) | Confirmación de acciones en dos pasos controlada por el sistema | 5 | Aceptado |
| [ADR-034](ADRs-IT5#adr-034-adaptador-del-motor-de-lenguaje-con-interfaz-estable-y-fallback) | Adaptador del motor de lenguaje, con interfaz estable y fallback | 5 | Aceptado |
| [ADR-035](ADRs-IT5#adr-035-minimizaci%C3%B3n-de-datos-enviados-al-motor-de-lenguaje) | Minimización de datos enviados al motor de lenguaje | 5 | Aceptado |
| [ADR-036](ADRs-IT5#adr-036-assistant-service-sin-estado-conversaci%C3%B3n-en-almac%C3%A9n-propio-y-escalado-independiente) | Assistant Service sin estado, conversación en almacén propio y escalado independiente | 5 | Aceptado |