## Actores Externos
- **Viajero:** Usuario final web/móvil.
- **Sistemas de terceros:** Aerolíneas, hoteles, autos, trenes, autobuses.
- **Proveedores de correo electrónico.**
- **Agencia de viajes preferida** del usuario.
- **Equipo de datos** (Analítica).
- **Redes sociales** (Para compartir itinerarios).
- **Otros usuarios invitados**, que ven itinerarios compartidos.

---

## Diagrama de Contexto

```mermaid
graph TD
    %% Actores Externos (Afuera del recuadro)
    ViajeroWeb[Viajero Web] -->|HTTPS / REST| Trotamundos
    ViajeroMovil[Viajero Móvil + GPS] -->|HTTPS / REST| Trotamundos
    ProveedoresCorreo[Proveedores de Correo] -->|IMAP / APIs| Trotamundos
    Trotamundos <-->|APIs Estándar| Terceros[Sistemas de Terceros]
    Trotamundos -->|Soporte| Agencia[Agencia de Viajes Preferida]
    EquipoDatos[Equipo de Datos] -->|Consultas Analíticas| Trotamundos
    RedesSociales[Redes Sociales] -.->|Compartir Itinerarios| Trotamundos
    Invitados[Usuarios Invitados] -->|Ver Itinerarios| Trotamundos

    %% Límites del Sistema (Adentro del recuadro)
    subgraph Sistema Trotamundos
        Trotamundos[Panel de Gestión de Viajes]
    end