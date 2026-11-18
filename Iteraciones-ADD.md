# Iteraciones ADD

Aplicamos ADD siguiendo el roadmap de Cervantes y Kazman para sistemas *greenfield* en un dominio maduro: primero la estructura general, después la funcionalidad primaria y por último los atributos de calidad.

| Iteración | Objetivo | Drivers principales | Elementos refinados | ADRs | Estado |
|---|---|---|---|---|---|
| [1](Iteracion-1) | Establecer la estructura general del sistema | CRN-1, QA-1, QA-4, QA-5, QA-6, CRN-2, CRN-3 | El sistema completo (caja negra del diagrama de contexto) | [001 a 009](ADRs-IT1) | Completa |
| [2](Iteracion-2) | Estructuras que soportan la funcionalidad primaria | UC1, UC4, UC9, CRN-6, QA-2, QA-3 | Trip Command y Trip Query (capas y modelo de dominio) | [010 a 014](ADRs-IT2) | Completa |
| [3](Iteracion-3) | Disponibilidad, escalabilidad y frescura en ejecución | QA-1, QA-4, QA-5, QA-10, CRN-3, CRN-7, CRN-10, CRN-11, CRN-12 | Infraestructura de despliegue, datos, Kafka y conectores | [015 a 021](ADRs-IT3) | Completa |
| [4](Iteracion-4) | Seguridad, interoperabilidad, evolucionabilidad y funcionalidad secundaria | QA-6, QA-7, QA-8, QA-9, QA-11, CRN-5, UC2, UC3, UC5–UC8 | Interior de los servicios de ingesta, modelo de dominio y componentes nuevos | [022 a 030](ADRs-IT4) | Completa |

## Evolución del Design Kanban

| Driver | Tras It1 | Tras It2 | Tras It3 | Tras It4 |
|---|---|---|---|---|
| QA-1 Frescura | Parcial | Parcial | **Completo** | Completo |
| QA-2 / QA-3 Latencia | No abordado | Parcial | **Completo** | Completo |
| QA-4 Disponibilidad | Parcial | Parcial | **Completo** | Completo |
| QA-5 Escalabilidad | Parcial | Parcial | **Completo** | Completo |
| QA-6 Seguridad de correos | Parcial | Parcial | Parcial | **Completo** |
| QA-7 Itinerarios compartidos | No abordado | No abordado | No abordado | **Completo** |
| QA-8 Interoperabilidad | No abordado | Parcial | Parcial | **Completo** |
| QA-9 Nuevos transportes | No abordado | No abordado | No abordado | **Completo** |
| QA-10 Multirregión | No abordado | No abordado | Parcial | **Completo** |
| QA-11 GPS | No abordado | No abordado | No abordado | **Completo** |
| UC1, UC4, UC9 (primarios) | Parcial | Parcial | Parcial | **Completo** |
| UC2, UC3, UC5–UC8 (secundarios) | No abordado | No abordado / Parcial | No abordado / Parcial | **Completo** |

## Próximos pasos

* **Prototipo:** implementar el camino vertical a partir de los contratos `openapi.yaml` y `asyncapi.yaml` definidos en la Iteración 4.
* **Segunda entrega:** nueva iteración ADD para el módulo avanzado (Sistema de Recomendación o Asistente Virtual).


* * *

## Ampliación 2ª entrega

> **Nota:** esta sección corresponde al módulo avanzado de la segunda entrega (Opción B: Asistente Virtual). No modifica la tabla de las Iteraciones 1 a 4 ni su Design Kanban.

| Iteración | Objetivo | Drivers principales | Elementos refinados | ADRs | Estado |
|---|---|---|---|---|---|
| [5](Iteracion-5) | Incorporar el asistente virtual reutilizando, sin modificar, las capacidades existentes | UC10 a UC13, QA-12 a QA-17, CON-6, CRN-16, CRN-17 | Assistant Service (nuevo) y su integración con los servicios existentes | [031 a 036](ADRs-IT5) | Completa (a nivel de diseño) |

### Design Kanban de la ampliación

| Driver | Antes de It5 | Tras It5 |
|---|---|---|
| UC10, UC11, UC12, UC13 | No abordado | **Completo** |
| QA-13, QA-14, QA-15, QA-16, QA-17 | No abordado | **Completo** |
| QA-12 Latencia del asistente | No abordado | Parcial (depende del proveedor) |
| CRN-16, CRN-17, CRN-20 | No abordado | **Completo** |
| CRN-18 Contenido no confiable | No abordado | Parcial (mitigado) |
| CRN-19 Compatibilidad con interfaces existentes | No abordado | No abordado (a validar con el prototipo) |