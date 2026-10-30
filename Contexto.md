# Diagrama de Contexto

El diagrama de contexto define el límite del sistema Trotamundos y sus interacciones con los actores externos. Se usa como punto de partida de la Iteración 1 de ADD, donde el sistema se trata como una caja negra que se descompone.

## Actores y sistemas externos

| Actor / Sistema | Tipo | Interacción con Trotamundos |
|---|---|---|
| **Viajero (Web)** | Usuario | Consulta su panel de viajes y gestiona reservas manualmente. |
| **Viajero (Móvil)** | Usuario | Igual que en web, más el uso del GPS para ubicarse en el contexto del viaje. |
| **Personas designadas** | Usuario | Ven los itinerarios que un viajero compartió con ellas. |
| **Equipo de datos** | Usuario interno | Ejecuta consultas analíticas pesadas (tendencias, destinos, cancelaciones). |
| **Proveedores de correo** | Sistema externo | Trotamundos lee los correos de reservas con autorización OAuth; el proveedor notifica cuando llegan correos nuevos. |
| **Sistemas de terceros** | Sistema externo | Aerolíneas, hoteles, rentadoras, trenes y buses: intercambian detalles, cambios y cancelaciones por APIs estándar. |
| **Agencia de viajes preferida** | Sistema externo | Recibe casos de soporte y responde para resolver problemas. |
| **Redes sociales** | Sistema externo | Trotamundos publica itinerarios con un link protegido. |

## Diagrama

```mermaid
flowchart LR
    VW(["Viajero<br/>(Web)"])
    VM(["Viajero<br/>(Móvil + GPS)"])
    INV(["Personas designadas"])
    ED(["Equipo de datos"])

    subgraph SYS [" Límite del sistema "]
        T["<b>Trotamundos</b><br/>Panel de gestión de viajes"]
    end

    MAIL(["Proveedores de correo<br/>(Gmail, Outlook, IMAP)"])
    PROV(["Sistemas de terceros<br/>(aerolíneas, hoteles,<br/>rentadoras, trenes, buses)"])
    AGE(["Agencia de viajes<br/>preferida"])
    RS(["Redes sociales"])

    VW -->|"Consulta y gestiona viajes<br/>(HTTPS)"| T
    VM -->|"Consulta viajes, ubicación<br/>(HTTPS)"| T
    INV -->|"Ve itinerarios compartidos"| T
    ED -->|"Consultas analíticas"| T

    T -->|"Lee correos de reservas<br/>(OAuth)"| MAIL
    MAIL -.->|"Notifica correos nuevos"| T
    T <-->|"Reservas, cambios y<br/>cancelaciones (APIs estándar)"| PROV
    T <-->|"Casos de soporte"| AGE
    T -->|"Publica itinerario<br/>(link protegido)"| RS

    classDef sys fill:#E6F1FB,stroke:#185FA5,stroke-width:2px,color:#0C447C
    classDef user fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef ext fill:#F1EFE8,stroke:#5F5E5A,color:#2C2C2A
    class T sys
    class VW,VM,INV,ED user
    class MAIL,PROV,AGE,RS ext
```

> En verde, los usuarios. En gris, los sistemas externos. En azul, el sistema a diseñar.