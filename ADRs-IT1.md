# ADR-005: Clientes Web (SPA) y Móvil Desacoplados vía API Gateway

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
El sistema Trotamundos debe ser accesible tanto desde navegadores web como desde dispositivos móviles. Se requiere garantizar latencias de visualización inferiores a 800 ms en web y 1,4 s en redes móviles, soportando renderizado eficiente y desacoplado de la lógica interna de negocio.

## Drivers de la decisión
* **CON-1:** Acceso mediante aplicaciones web y móviles.
* **QA-2:** Latencia en visualización web < 800 ms.
* **QA-3:** Latencia en visualización móvil < 1,4 s.
* **QA-4:** Alta disponibilidad (99,988 %).

## Opciones consideradas
* **Opción 1:** Aplicación Web Monolítica con renderizado en servidor (SSR) y vista móvil responsiva.
* **Opción 2:** Single Page Application (SPA) para web + Aplicación Móvil consumiendo APIs REST a través del API Gateway.
* **Opción 3:** Backend-for-Frontend (BFF) dedicado para cada tipo de cliente (BFF Web y BFF Móvil).

## Decisión
Opción elegida: **"Opción 2: Single Page Application (SPA) para web + Aplicación Móvil consumiendo APIs REST a través del API Gateway"**, porque desacopla la interfaz del back-end, distribuye archivos estáticos vía CDN y solicita únicamente payloads JSON compactos, minimizando el tráfico de red y garantizando las metas de latencia (QA-2 y QA-3).

### Consecuencias
* Positivas:
  * El API Gateway centraliza autenticación (JWT) y límites de tasa de forma homogénea para ambos clientes.
  * Los clientes consumen el endpoint `GET /v1/viajes/{id}` que retorna el itinerario precalculado en < 800 ms.
* Negativas:
  * Requiere mantener dos bases de código de interfaz de usuario separadas (web y móvil).

## Pros y contras de las opciones
* **Opción 1 (SSR):** Bueno porque unifica el código en el servidor. Malo porque cada interacción recarga HTML, aumentando la latencia y la carga bajo picos de concurrencia.
* **Opción 2 (SPA + Móvil):** Bueno porque solo transfiere JSON optimizado y aprovecha el modelo de lectura (Query Service). Malo porque exige gobernanza de contratos de API.
* **Opción 3 (BFF dedicado):** Bueno para personalizar payloads al extremo. Malo porque agrega capas de red y componentes innecesarios para el MVP.

# ADR-011: Modelo de Dominio Rico con Agregador Raíz "Viaje" en el Command Service

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
Las reservas de transporte y alojamiento ingresan al sistema desde múltiples fuentes heterogéneas (correos parseados, APIs de aerolíneas y cargas manuales). Existe un alto riesgo de inconsistencia y duplicación de reservas (CRN-6) si un mismo itinerario arriba por varias vías. Se requiere modelar el negocio asegurando que las reglas de consolidación y deduplicación estén encapsuladas y aisladas de la infraestructura.

## Drivers de la decisión
* **CRN-6:** Lógica para unificar reservas repetidas y evitar duplicados.
* **UC1:** Ingesta y escaneo automático de reservas por correo.
* **UC4:** Visualización consolidada del viaje.
* **UC9:** Ingesta de detalles y cambios desde APIs de terceros.
* **Mantenibilidad:** Evitar deuda técnica y dispersión de lógica de negocio ("No hay atajos").

## Opciones consideradas
* **Opción 1:** Modelo de Dominio Anémico (CRUD plano con solo atributos y getters/setters; lógica dispersa en servicios).
* **Opción 2:** Modelo de Dominio Rico con "Viaje" como Aggregate Root en el Command Service.
* **Opción 3:** Lógica de deduplicación delegada exclusivamente en restricciones únicas de la base de datos.

## Decisión
Opción elegida: **"Opción 2: Modelo de Dominio Rico con Viaje como Aggregate Root en el Trip Command Service"**, porque garantiza alta cohesión, encapsulamiento estricto y testeabilidad unitaria sin dependencias externas. La regla para comparar códigos PNR (`esMismaReserva`) y fusionar datos repetidos pertenece conceptualmente a la entidad del viaje.

### Consecuencias
* Positivas:
  * Las reglas de negocio (invariantes de fechas, estados, deduplicación) están centralizadas en la clase `Viaje`.
  * Fácilmente testeable mediante pruebas unitarias puras sin levantar base de datos ni Kafka.
* Negativas:
  * Requiere mapeo objeto-relacional entre las entidades y las tablas SQL.

## Pros y contras de las opciones
* **Opción 1 (Anémico):** Bueno porque es rápido de codificar al inicio. Malo porque la lógica de deduplicación queda repetida en múltiples controladores y workers.
* **Opción 2 (Dominio Rico):** Bueno porque protege los invariantes del viaje de forma atómica en memoria antes de persistir. Malo porque requiere mayor disciplina de diseño.
* **Opción 3 (Solo Base de Datos):** Bueno porque la base rechaza duplicados por clave. Malo porque no permite fusionar ni enriquecer datos de reservas preexistentes (solo falla por error).

# ADR-012: Adopción de la Arquitectura de Referencia "Service Application" en Capas

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
Los microservicios de back-end carecen de interfaz de usuario propia: se comunican exclusivamente mediante APIs REST sincrónicas y eventos asíncronos en Kafka. Se requiere una estructura interna estandarizada para organizar el código de cada servicio, separando las responsabilidades de red, lógica de negocio y persistencia.

## Drivers de la decisión
* **Evolucionabilidad y Mantenibilidad:** Capacidad de cambiar componentes de infraestructura sin tocar la lógica del dominio.
* **CRN-1:** Establecer estructuras internas ordenadas y reproducibles.
* **Trazabilidad metodológica:** Alineación con las arquitecturas de referencia de la cátedra (filmina 33).

## Opciones consideradas
* **Opción 1:** Arquitectura Plana (controladores que hacen llamadas directas a la base de datos).
* **Opción 2:** Service Application Reference Architecture (Capas: API Layer -> Business Layer -> Data Layer).
* **Opción 3:** Arquitectura Hexagonal completa (puertos y adaptadores formales en cada interfaz).

## Decisión
Opción elegida: **"Opción 2: Service Application Reference Architecture"**, porque proporciona la separación de responsabilidades estándar para servicios sin UI. La capa API gestiona HTTP/Kafka; la capa de negocio coordina el modelo de dominio; y la capa de datos encapsula el acceso a base de datos mediante repositorios.

### Consecuencias
* Positivas:
  * Estructura homogénea y predecible en todos los microservicios.
  * Controladores delgados (*thin controllers*), sin SQL ni lógica compleja.
  * El modelo de dominio es independiente del protocolo de transporte.
* Negativas:
  * Requiere mapeo explícito de objetos entre capas (DTOs a Entidades).

## Pros y contras de las opciones
* **Opción 1 (Plana):** Bueno porque reduce archivos iniciales. Malo porque acopla el código al framework y anula los tests unitarios reales.
* **Opción 2 (Service Application):** Bueno porque es el estándar industrial para APIs empresariales y aísla Kafka de la lógica de negocio. Malo porque suma clases intermedias.
* **Opción 3 (Hexagonal pura):** Bueno para independencia extrema. Malo porque introduce una sobrecarga de abstracción desproporcionada para el alcance del MVP.

# ADR-012: Adopción de la Arquitectura de Referencia "Service Application" en Capas

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
Los microservicios de back-end carecen de interfaz de usuario propia: se comunican exclusivamente mediante APIs REST sincrónicas y eventos asíncronos en Kafka. Se requiere una estructura interna estandarizada para organizar el código de cada servicio, separando las responsabilidades de red, lógica de negocio y persistencia.

## Drivers de la decisión
* **Evolucionabilidad y Mantenibilidad:** Capacidad de cambiar componentes de infraestructura sin tocar la lógica del dominio.
* **CRN-1:** Establecer estructuras internas ordenadas y reproducibles.
* **Trazabilidad metodológica:** Alineación con las arquitecturas de referencia de la cátedra (filmina 33).

## Opciones consideradas
* **Opción 1:** Arquitectura Plana (controladores que hacen llamadas directas a la base de datos).
* **Opción 2:** Service Application Reference Architecture (Capas: API Layer -> Business Layer -> Data Layer).
* **Opción 3:** Arquitectura Hexagonal completa (puertos y adaptadores formales en cada interfaz).

## Decisión
Opción elegida: **"Opción 2: Service Application Reference Architecture"**, porque proporciona la separación de responsabilidades estándar para servicios sin UI. La capa API gestiona HTTP/Kafka; la capa de negocio coordina el modelo de dominio; y la capa de datos encapsula el acceso a base de datos mediante repositorios.

### Consecuencias
* Positivas:
  * Estructura homogénea y predecible en todos los microservicios.
  * Controladores delgados (*thin controllers*), sin SQL ni lógica compleja.
  * El modelo de dominio es independiente del protocolo de transporte.
* Negativas:
  * Requiere mapeo explícito de objetos entre capas (DTOs a Entidades).

## Pros y contras de las opciones
* **Opción 1 (Plana):** Bueno porque reduce archivos iniciales. Malo porque acopla el código al framework y anula los tests unitarios reales.
* **Opción 2 (Service Application):** Bueno porque es el estándar industrial para APIs empresariales y aísla Kafka de la lógica de negocio. Malo porque suma clases intermedias.
* **Opción 3 (Hexagonal pura):** Bueno para independencia extrema. Malo porque introduce una sobrecarga de abstracción desproporcionada para el alcance del MVP.

# ADR-013: Persistencia Políglota — Base Relacional (PostgreSQL) para Command y Base Documental (MongoDB/Redis) para Query

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
La separación CQRS (ADR-002) exige definir la estrategia de almacenamiento concreta para cada camino. El flujo de escritura (Command) requiere transacciones ACID para evitar inconsistencias al unificar reservas. El flujo de consulta (Query) debe soportar 2 millones de usuarios semanales y responder el panel en < 800 ms (QA-2) y < 1,4 s en móvil (QA-3), sin degradarse por escrituras masivas.

## Drivers de la decisión
* **QA-2 / QA-3:** Latencia de lectura < 800 ms en web y < 1,4 s en móvil.
* **QA-4:** Disponibilidad 99,988 % (aislamiento de fallas en lectura).
* **QA-5:** Escalabilidad para 15 millones de cuentas y picos de 5x.
* **CRN-6:** Consistencia transaccional para unificar reservas sin condiciones de carrera.

## Opciones consideradas
* **Opción 1:** Base de Datos Relacional Única compartida para Command y Query con réplicas de lectura.
* **Opción 2:** Persistencia Políglota — Base Relacional (PostgreSQL) en Command + Base No Relacional/Documental (MongoDB o Redis) en Query.
* **Opción 3:** Base NoSQL única para ambos caminos.

## Decisión
Opción elegida: **"Opción 2: Persistencia Políglota — PostgreSQL para Command y Almacén Documental para Query"**, porque capitaliza las ventajas de cada tecnología según el caso de uso: transacciones ACID para consolidar de forma atómica en escritura, y documentos JSON precalculados en lectura para resolver consultas en `O(1)` sin costosos *JOINs*.

### Consecuencias
* Positivas:
  * El panel de lectura cumple holgadamente los < 800 ms al evitar *JOINs* relacionales pesados.
  * Si la base relacional experimenta mantenimiento o lentitud, las consultas de usuarios no se interrumpen (QA-4).
  * Escalabilidad independiente de bajo costo para absorber tráfico masivo de lectura.
* Negativas:
  * Introduce consistencia eventual entre la escritura en PostgreSQL y la proyección en el modelo de lectura vía Kafka.
  * Requiere operar dos motores de base de datos distintos.

## Pros y contras de las opciones
* **Opción 1 (Relacional única con réplicas):** Bueno porque usa un solo motor. Malo porque las consultas de lectura siguen atadas a *JOINs* entre tablas normalizadas, arriesgando la cota de 800 ms bajo concurrencia.
* **Opción 2 (Políglota):** Bueno porque optimiza cada base para su función (ACID para escribir, sin *JOINs* para leer). Malo porque agrega sincronización asíncrona por broker.
* **Opción 3 (NoSQL única):** Bueno por stack unificado. Malo porque la falta de transacciones ACID relacionales complica evitar duplicados ante reservas concurrentes.

# ADR-014: Documentación de APIs REST con Swagger/OpenAPI y Eventos JSON en Kafka

* **Estado:** aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de Arquitectura Trotamundos
* **Iteración ADD:** Iteración 2

## Contexto y problema
Los microservicios de Trotamundos exponen endpoints REST y publican/consumen eventos en Kafka. Se requiere una forma estándar, accesible y visual de documentar los contratos de las APIs REST para permitir pruebas interactivas durante el desarrollo del prototipo ejecutable (MVP), alineándose con las directivas de la cátedra (filmina 35).

## Drivers de la decisión
* **CRN-5:** Selección de herramientas para documentación de APIs (filmina 35).
* **CON-2:** Uso de APIs estándar para integración con clientes y terceros.
* **QA-8:** Interoperabilidad y claridad en el intercambio de datos.
* **Criterios de evaluación del TPE:** Capacidad de probar interactivamente el prototipo.

## Opciones consideradas
* **Opción 1:** Sin documentación formal (código puro sin herramientas interactivas).
* **Opción 2:** REST + JSON documentado con Swagger / OpenAPI (Filmina 35) y esquemas JSON para Kafka.
* **Opción 3:** Documentación manual estática en páginas de la Wiki o archivos de texto.

## Decisión
Opción elegida: **"Opción 2: REST + JSON documentado con Swagger / OpenAPI y esquemas JSON para Kafka"**, porque sigue al pie de la letra la directiva de la filmina 35 de la cátedra. Permite que cualquier desarrollador o docente pruebe los endpoints directamente desde el navegador mediante Swagger UI (`/swagger-ui`), sin sobrecarga operativa.

### Consecuencias
* Positivas:
  * Los endpoints REST quedan documentados interactivamente y autogenerados a partir del código.
  * Facilita demostraciones y pruebas del prototipo sin depender de herramientas externas como Postman.
  * Para Kafka, alcanza con definir el formato JSON estandarizado del mensaje, manteniendo el diseño simple.
* Negativas:
  * Requiere agregar la librería de Swagger/Springdoc en los proyectos de microservicios.

## Pros y contras de las opciones
* **Opción 1 (Sin documentación):** Bueno porque no suma librerías. Malo porque dificulta evaluar el prototipo y contradice las recomendaciones de la cátedra.
* **Opción 2 (Swagger/OpenAPI):** Bueno porque está validado en la filmina 35 y expone la UI web para pruebas inmediatas. Malo porque exige mantener las anotaciones al día.
* **Opción 3 (Manual en Wiki):** Bueno porque es texto libre. Malo porque se desactualiza rápido y no permite probar endpoints en vivo.