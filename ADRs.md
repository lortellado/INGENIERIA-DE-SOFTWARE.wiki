# ADR-001: Desacoplar consulta de ingesta mediante servicios independientes y bus de eventos

* **Estado:** Aceptado
* **Fecha:** 2026-10-28
* **Iteración ADD:** Iteración 1

## Contexto y problema
Trotamundos debe responder consultas del panel en < 800 ms y soportar caídas o demoras de aerolíneas y correos sin superar 5 min/mes de inactividad (QA-4). Un programa único acoplaría la lectura a las fallas de la ingesta.

## Drivers de la decisión
* QA-4 (Disponibilidad ≤ 5 min/mes de inactividad)
* QA-5 (Escalabilidad y absorción de picos)
* QA-2 (Respuesta web < 800 ms)
* CRN-2 (Aislar analítica pesada)

## Opciones consideradas
* Opción 1: Monolito tradicional
* Opción 2: Microservicios con llamadas HTTP síncronas directas
* Opción 3: Microservicios con separación de lectura/ingesta y bus de eventos

## Decisión
Opción elegida: **Opción 3**, porque aísla fallas: si la ingesta de correos o una aerolínea colapsa, el servicio de lectura sigue online sirviendo el itinerario sin violar el SLA de 99,988 % (QA-4).

### Consecuencias
* **Positivas:** El panel responde en milisegundos; alta disponibilidad ante fallas externas; picos absorbidos por el bus.
* **Negativas:** Mayor complejidad operativa y consistencia eventual (las reservas tardan unos segundos en impactar).

## Pros y contras de las opciones

### Opción 1: Monolito tradicional
* Bueno, porque es simple de desarrollar.
* Malo, porque una falla en la ingesta o una consulta analítica apaga todo el sistema (viola QA-4).

### Opción 2: Microservicios con HTTP directo
* Bueno, porque desacopla el código.
* Malo, porque la lentitud de un tercero traba a todos los servicios en cadena.

### Opción 3: Microservicios con bus de eventos (Elegida)
* Bueno, porque desacopla en el tiempo: las fallas de terceros no bloquean al usuario.
* Malo, porque requiere operar un bus de mensajería asíncrona.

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

