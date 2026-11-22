# Prototipo

> Segunda entrega. El código está en el repositorio, en la carpeta [`prototipo-asistente/`](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/tree/main/prototipo-asistente). Esta página documenta el alcance, cómo ejecutarlo y la trazabilidad con los ADR.

## Alcance

Prototipo funcional (MVP) del **Assistant Service** definido en la Iteración 5, con enfoque *spec-driven*: primero los contratos (`specs/openapi.yaml` y `specs/asyncapi.yaml`, ADR-026) y luego el código, con una prueba que verifica que ambos coinciden.

Cubre los casos de uso **UC10** (consultas), **UC11** (cambio con confirmación), **UC12** (guías) y **UC13** (derivación) y los escenarios de calidad **QA-13 a QA-17**. No cubre las Iteraciones 1–4: esos servicios están simulados.

## Qué está implementado y qué está simulado

* **Implementado:** Conversation API, Conversation Manager, Tool Executor, Action Confirmation Manager, Escalation Policy, Guide Catalog, Language Model Port (timeout + circuit breaker + fallback), Data Minimizer, Conversation Store (con TTL), límite por usuario y tope de concurrencia, Audit Publisher.
* **Simulado:** Trip Query, Trip Command, Agency Integration, Audit Log, API Gateway / Identity Provider y el **modelo de lenguaje** (un adaptador por reglas, intercambiable por uno real sin tocar los demás componentes).

## Cómo ejecutarlo

Requiere solo Python 3.9 o superior, sin instalar paquetes. Desde la carpeta `prototipo-asistente/`:

```
python3 -m trotamundos_asistente chat --usuario ana
python3 -m trotamundos_asistente servidor --puerto 8080
python3 -m unittest discover -s tests -t . -v
```

* `chat`: conversación por consola (usuarios de prueba: `ana` y `beto`). La opción `--falla-modelo` simula la caída del modelo.
* `servidor`: API REST en `http://127.0.0.1:8080` (sin interfaz visual; el contrato está en `specs/openapi.yaml`).
* `unittest`: ejecuta las 74 pruebas automáticas.

## Guía de uso del chat

Las acciones soportadas son: ver mis viajes, ver el detalle de un viaje, proponer un cambio de fecha en una reserva (con confirmación aparte), recibir una guía de ayuda y ser derivado a la agencia. Ejemplos de frases y una conversación completa en [`EJEMPLOS.md`](https://github.com/lortellado/INGENIERIA-DE-SOFTWARE/blob/main/prototipo-asistente/EJEMPLOS.md).

## Trazabilidad

| ADR | Componente | Archivo | Prueba |
|---|---|---|---|
| ADR-031 | Tool Executor, Escalation Policy, Guide Catalog | `herramientas.py`, `politica.py`, `guias.py` | `test_funcional.py`, `test_seguridad.py` |
| ADR-032 | Conversation API (identidad por JWT) | `api.py`, `sesion.py` | `test_seguridad.py` (QA-13) |
| ADR-033 | Action Confirmation Manager | `confirmaciones.py` | `test_confirmacion.py` (QA-14) |
| ADR-034 | Language Model Port | `modelo.py`, `adaptadores.py` | `test_disponibilidad.py` (QA-15), `test_modificabilidad.py` (QA-16) |
| ADR-035 | Data Minimizer | `minimizador.py` | `test_seguridad.py` |
| ADR-036 | Conversation Store, límites | `almacen.py`, `limites.py` | `test_limites.py` (QA-17) |
| ADR-026 | Contratos spec-first | `specs/` | `test_contrato.py` |

## Resultados de las pruebas

74 pruebas automáticas, todas pasan. Ejemplos por escenario:

* **QA-13:** pedir el viaje de otro usuario no revela datos ni llegan al modelo; ninguna herramienta recibe un usuario; las herramientas inexistentes se rechazan y se auditan.
* **QA-14:** proponer no modifica nada; confirmar es de un solo uso (10 confirmaciones simultáneas aplican una sola); la confirmación vence a los 5 minutos; otro usuario recibe 403 y queda auditado.
* **QA-15:** con el modelo caído responde 503 con alternativas, el panel sigue funcionando, las guías y derivaciones siguen, y el circuit breaker evita insistir.
* **QA-16:** otro adaptador funciona sin cambios en el resto; ningún componente referencia un adaptador concreto.
* **QA-17:** el mensaje 21 del minuto recibe 429; en un pico de 24 usuarios nunca hay más de 8 turnos simultáneos y el panel responde igual.

## Supuestos y limitaciones

* Los valores de configuración (expiración de 5 min, historial de 24 h, 20 mensajes por minuto, etc.) son supuestos del grupo definidos en el Step 7 de la Iteración 5 y están reunidos en `config.py`.
* Los contratos de los servicios existentes son supuestos (CRN-19), documentados en `simulators/servicios.py`.
* El almacenamiento es en memoria y el servidor corre en una sola instancia.
* El modelo de lenguaje es un simulador por reglas: entiende frases simples con palabras clave, no lenguaje libre.
