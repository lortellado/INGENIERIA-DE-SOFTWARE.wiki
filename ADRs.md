 # ADR-001: Desacoplar consulta de ingesta mediante servicios independientes y bus de eventos
  
    * **Estado:** Aceptado
    * **Fecha:** 2026-10-28
    * **Iteración ADD:** Iteración 1
  
    ## Contexto y problema
    Trotamundos debe responder consultas del panel en < 800 ms y soportar caídas o demoras de aerolíneas y correos sin superar 5  
  min/mes de inactividad (QA-4). Un programa único acoplaría la lectura a las fallas de la ingesta.
  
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
    Opción elegida: **Opción 3**, porque aísla fallas: si la ingesta de correos o una aerolínea colapsa, el servicio de lectura   
  sigue online sirviendo el itinerario sin violar el SLA de 99,988 % (QA-4).
  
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