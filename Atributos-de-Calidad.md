# Atributos de calidad

Escenarios según la plantilla de 6 partes del SEI. Priorización en [Utility tree](Utility-tree).

## QA-1 · Performance: latencia de actualización (H,H)

| Parte | Valor |
|---|---|
| Source | Sistema externo de viajes (aerolínea, rentadora, hotel) o proveedor de correo |
| Stimulus | Se genera, modifica o cancela una reserva en la fuente |
| Artifact | Pipeline de ingesta y actualización de itinerarios |
| Environment | Operación normal |
| Response | La reserva se detecta, normaliza, se asocia al viaje y se muestra en la app |
| Response measure | ≤ 5 min desde su generación en la fuente, en el 99 % de los casos |

## QA-4 · Availability: disponibilidad global (H,H)

| Parte | Valor |
|---|---|
| Source | Falla de infraestructura (instancia, nodo o zona de disponibilidad) |
| Stimulus | Una instancia o una zona completa deja de responder |
| Artifact | Servicios de consulta y API del sistema |
| Environment | Operación normal, incluyendo horas pico |
| Response | Se detecta la falla, el tráfico se redirige a réplicas sanas y el servicio continúa |
| Response measure | ≤ 5 min/mes de downtime no planificado (≈ 99.988 %); failover automático en < 60 s |

## QA-5 · Scalability: picos por disrupciones (H,H)

| Parte | Valor |
|---|---|
| Source | Usuarios activos (millones) durante una disrupción masiva (ej. clima) |
| Stimulus | El tráfico sube ×10 sobre el promedio |
| Artifact | Capa de consulta, API y pipeline de ingesta |
| Environment | Sobrecarga (pico extremo) |
| Response | El sistema escala automáticamente y sigue atendiendo |
| Response measure | Latencia web p95 ≤ 960 ms (800 ms + 20 %); < 1 % de errores por saturación  |

## QA-7 · Interoperability: proveedores de correo (H,H)

| Parte | Valor |
|---|---|
| Source | Usuario que conecta su cuenta de correo (Gmail, Outlook, IMAP) |
| Stimulus | Autoriza la conexión y llegan correos relacionados con viajes |
| Artifact | Módulo de procesamiento de correo |
| Environment | Operación normal, con hasta 15 M de cuentas |
| Response | Se escanean los correos (respetando filtros y whitelists), se extrae la reserva y se agrega al itinerario sin duplicarla |
| Response measure | Reserva creada en ≤ 3 min desde que llega el correo; 0 duplicados; nuevo proveedor de correo agregado sin modificar el core |

## QA-9 · Security: acceso a correos (H,H)

| Parte | Valor |
|---|---|
| Source | Atacante externo o servicio interno comprometido |
| Stimulus | Intenta obtener o usar las credenciales (tokens) de correo de los usuarios |
| Artifact | Almacén de credenciales y módulo de acceso al correo |
| Environment | Operación normal |
| Response | Se deniega el acceso, los tokens están cifrados y con permisos mínimos (solo lectura), el intento se registra y se alerta |
| Response measure | 0 correos o credenciales expuestos; 100 % de intentos registrados; revocación efectiva en ≤ 1 min |