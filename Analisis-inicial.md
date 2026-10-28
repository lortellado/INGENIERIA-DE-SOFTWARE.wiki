# ADR-001: Desacoplar la consulta de viajes de la ingesta de reservas usando servicios independientes y un bus de eventos

* **Estado:** Aceptado
* **Fecha:** 2026-10-28
* **Decisores:** Equipo de arquitectura Trotamundos
* **Iteración ADD:** Iteración 1

## Contexto y problema
Trotamundos tiene dos trabajos completamente distintos:
1. **Mostrar itinerarios rápido:** Millones de usuarios quieren ver sus viajes en menos de 800 ms desde la web o el móvil.
2. **Procesar reservas externas:** El sistema debe escanear miles de correos y consultar APIs de aerolíneas que pueden andar lentas o fallar.

Si metemos todo en un solo programa y una sola base de datos, el día que colapse la lectura de correos o una aerolínea no responda, se cae la aplicación entera, violando la regla innegociable de no superar 5 minutos de caída al mes (SLA 99,988 % de QA-4).

## Drivers de la decisión
* QA-4 (Disponibilidad): Máximo 5 minutos de inactividad no planificada al mes.
* QA-5 (Escalabilidad): Soportar 15 millones de cuentas y absorber picos masivos de reservas.
* QA-2 / QA-3 (Latencia): Respuesta web en < 800 ms y móvil en < 1,4 s.
* QA-1 (Frescura): Actualizaciones visibles en menos de 5 minutos.
* CRN-2 (Aislar analítica): Las consultas pesadas del equipo de datos no deben frenar a los usuarios.

## Opciones consideradas
* Opción 1: Monolito tradicional (un solo programa y una sola base de datos para todo).
* Opción 2: Microservicios conectados por llamadas directas (HTTP / REST síncrono).
* Opción 3: Separar lectura de ingesta (CQRS) con servicios independientes comunicados mediante un bus de eventos (asíncrono).

## Decisión
Opción elegida: **Opción 3**, porque aísla las fallas:
* Si el servicio que lee correos se satura o una aerolínea externa se cae, **el servicio que muestra los viajes sigue funcionando sin enterarse**, garantizando la disponibilidad (QA-4).
* El usuario consulta datos que ya están masticados y listos en memoria, respondiendo en milisegundos (QA-2/3).
* El bus de eventos funciona como una cinta transportadora (buffer) que absorbe los picos de reservas sin saturar a nadie (QA-5).

### Consecuencias
* **Positivas:**
  * Si falla una integración externa o el escaneo de correos, los usuarios siguen viendo sus viajes (se cumple QA-4).
  * La lectura del dashboard es ultrarrápida porque no compite contra escrituras pesadas (se cumple QA-2/3).
  * El equipo de datos puede tomar eventos del bus sin tocar la base de los usuarios (se cumple CRN-2).
* **Negativas:**
  * Mayor complejidad: hay que coordinar varios servicios y un bus de eventos en lugar de un único programa.
  * Consistencia eventual: cuando entra un correo, el viaje tarda unos segundos en impactar en la pantalla (totalmente aceptable para la cota de 5 minutos de QA-1).

## Pros y contras de las opciones

### Opción 1: Monolito tradicional
* Bueno, porque es muy simple de programar y desplegar al principio.
* Malo, porque cualquier falla o lentitud al procesar correos agota los recursos y apaga el sistema entero (viola QA-4).
* Malo, porque no permite escalar solo la parte que procesa correos ante un pico.

### Opción 2: Microservicios con llamadas directas (HTTP)
* Bueno, porque divide el código en programas más chicos.
* Malo, porque si un servicio externo tarda en responder, traba a todos los que lo llamaron en cadena (fallas en cascada).

### Opción 3: Separar lectura de ingesta con bus de eventos (Elegida)
* Bueno, porque separa el tiempo: los servicios se mandan mensajes sin quedarse esperando respuesta bloqueados.
* Bueno, porque protege la experiencia del usuario final frente a problemas de terceros.
* Malo, porque operar un sistema distribuido y con eventos requiere más monitoreo.