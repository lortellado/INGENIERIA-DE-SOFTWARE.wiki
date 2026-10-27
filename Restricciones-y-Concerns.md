# Restricciones y concerns

## Restricciones (Constraints)
Condiciones innegociables impuestas sobre el diseño del sistema.

- **CON1:** Interfaz centrada en el viaje, accesible vía web y dispositivo móvil.
- **CON2:** Uso de APIs estándar para integrarse con sistemas de terceros (aerolíneas, hoteles, rentadoras).
- **CON3:** Interoperabilidad con proveedores de correo y redes sociales.
- **CON4:** Operación global, preparada para múltiples regiones.
- **CON5:** El acceso al correo de los usuarios requiere su autorización explícita.

## Preocupaciones Arquitectónicas (CRN)
Temas transversales que la arquitectura debe resolver sin afectar los flujos principales.

- **CRN1:** Establecer la estructura general del sistema.
- **CRN2:** Aislar las consultas analíticas pesadas de la operación del panel de usuarios.
- **CRN3:** Manejo de fallas y latencia de las APIs de terceros y proveedores de correo.
- **CRN4:** Protección de datos personales y de las credenciales de acceso al correo.