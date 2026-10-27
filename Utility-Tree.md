# Utility tree

Árbol de utilidad construido según Bass, Clements y Kazman (*Software Architecture in Practice*, 4ª ed., §19.4).
Cada hoja es un escenario de calidad etiquetado con **(valor de negocio, riesgo técnico)** en escala H/M/L.
Los escenarios completos de 6 partes están en [Atributos de calidad](Atributos-de-calidad).

> **Método:** el valor de negocio fue estimado por el grupo (no hay stakeholder disponible).
> El riesgo técnico fue estimado según nuestra experiencia y el dominio.

## Árbol

```
Utilidad
├── Performance
│   ├── Latencia de actualización
│   │   └── QA-1  Cambio en fuente externa → visible en app en < 5 min (H,H)
│   ├── Tiempo de respuesta web
│   │   └── QA-2  Dashboard web responde en ≤ 800 ms (H,M)
│   ├── Carga inicial en móvil
│   │   └── QA-3  First Contentful Paint < 1.4 s (H,M)
│   └── Aislamiento de analítica
│       └── QA-13 Consulta analítica pesada → latencia operativa degrada ≤ 10 % (M,H)
├── Availability
│   └── Disponibilidad global
│       └── QA-4  Falla de nodo/zona → sigue operando; ≤ 5 min/mes de downtime (H,H)
├── Scalability
│   └── Picos por disrupciones
│       └── QA-5  Tráfico ×10 → latencia no degrada más de 20 % (H,H)
├── Interoperability
│   ├── Proveedores de viaje   → QA-6  Nueva API estándar integrada sin tocar el core (H,M)
│   ├── Proveedores de correo  → QA-7  Gmail/Outlook/IMAP escaneados sin tocar el core (H,H)
│   └── Redes sociales         → QA-8  Itinerario compartido con formato de la red (M,L)
├── Security
│   ├── Acceso a correos       → QA-9  Credenciales protegidas, 0 correos expuestos (H,H)
│   └── Itinerarios compartidos→ QA-10 Acceso de no designados denegado y registrado (H,M)
├── Evolvability
│   └── Nuevos transportes     → QA-11 Nuevo tipo de reserva en ≤ 2 semanas sin tocar lo existente (H,M)
└── Usability / i18n
    └── Multirregión           → QA-12 Nueva región/idioma solo con configuración (M,M)
```

## Priorización

| ID | Atributo | Escenario (resumen) | Valor | Riesgo | Justificación |
|---|---|---|---|---|---|
| QA-1 | Performance | Actualización en < 5 min | H | H | Es la propuesta de valor; exige ingesta masiva |
| ... | ... | ... | ... | ... | ... |

## Primary drivers

QA-1, QA-4, QA-5, QA-7, QA-9 (todos H,H). Guían las primeras iteraciones ADD.

## Supuestos a validar

- ×10 de tráfico (QA-5), 2 semanas (QA-11), 10 % (QA-13): no figuran en el enunciado.