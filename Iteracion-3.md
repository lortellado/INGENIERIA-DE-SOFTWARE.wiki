<html><head></head><body><h1>Iteración 3</h1>
<h2>Step 1: Review inputs</h2>
<p>Partimos del Design Kanban de la Iteración 2. La estructura general (It1) y la funcionalidad primaria (It2) ya están resueltas, así que, siguiendo el roadmap de ADD para sistemas <em>greenfield</em>, ahora corresponde trabajar sobre los atributos de calidad que quedaron parcialmente abordados.</p>
<h3>Entradas de la iteración</h3>

Driver | Estado tras It2 | Qué falta
-- | -- | --
QA-1 Frescura < 5 min (H, H) | Parcial | La ingesta de correos se definió por sondeo, que no escala (ver tabla siguiente).
QA-4 Disponibilidad ≤ 5 min/mes (H, H) | Parcial | Command DB, Read DB y Kafka siguen siendo puntos únicos de falla.
QA-5 Escalabilidad ante picos (H, H) | Parcial | No hay autoescalado ni protección ante sobrecarga.
QA-2 / QA-3 Latencia web y móvil (H, M) | Parcial | Falta sostener la latencia durante los picos (caché, CDN).
QA-10 Multirregión (M, H) y CON-4 | No abordado | Falta la topología de despliegue.
CRN-3 Resiliencia ante terceros | Parcial | No hay timeouts, reintentos ni corte ante proveedores caídos.
CRN-7 Observabilidad | Parcial | No hay forma de medir QA-1 y QA-4.
CRN-10 Caché / CRN-11 Reintentos y DLQ | No abordado | Surgieron en la Iteración 2.
CRN-12 Publicación confiable de eventos (nuevo) | No abordado | Ver explicación abajo.


<h3>Nuevas concerns</h3>
<ul>
<li><strong>CRN-13 (Renovación de suscripciones push):</strong> las suscripciones de correo vencen (en Gmail, cada 7 días) y hay que renovarlas para 15 M de cuentas, o darlas de baja si el usuario revoca el permiso.</li>
<li><strong>CRN-14 (Costo de infraestructura):</strong> tres zonas por región y dos regiones aumentan el costo. Habrá que definir cómo reducir capacidad fuera de los picos.</li>
</ul>
<h3>Próxima iteración</h3>
<p><strong>Iteración 4:</strong> seguridad (QA-6, QA-7), interoperabilidad (QA-8) y evolucionabilidad (QA-9), refinando el interior de los servicios de ingesta, especificando los contratos formales (CRN-5) y completando la funcionalidad secundaria.</p></body></html>