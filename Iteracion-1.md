## Step 1: Review inputs                                                                                                      
                                                                                                                                  
    ### 1. Contexto Metodológico                                                                                                  
    * **Contexto:** Greenfield en dominio maduro (siguiendo el roadmap de Cervantes & Kazman, Cap. 4).                            
    * **Propósito del Diseño (Design Purpose):** Diseñar la arquitectura base del sistema "Trotamundos" y sentar los cimientos    
  técnicos para un prototipo ejecutable bajo el enfoque *Spec-driven development* que demuestre su viabilidad.                    
                                                                                                                                  
    ---                                                                                                                           
                                                                                                                                  
    ### 2. Tabla Resumen de Entradas                                                                                              
                                                                                                                                  
    | Categoría | Detalle |                                                                                                       
    |---|---|                                                                                                                     
    | **Design Purpose** | Greenfield: decisiones para construir la arquitectura macro y el prototipo ejecutable |                
    | **Primary Functionality** | UC1, UC4, UC9 |                                                                                 
    | **QA Scenarios (Primary Drivers)** | QA-1 (H, H), QA-4 (H, H), QA-5 (H, H), QA-6 (H, H) |                                   
    | **Constraints** | Todas: CON-1, CON-2, CON-3, CON-4, CON-5 |                                                                
    | **Concerns** | Todas: CRN-1, CRN-2, CRN-3, CRN-4 |                                                                          
                                                                                                                                  
    ---                                                                                                                           
                                                                                                                                  
    ### 3. Detalle de Entradas al Backlog                                                                                         
                                                                                                                                  
    #### Funcionalidad Primaria (Primary Functionality)                                                                           
    Son los casos de uso esenciales para el modelo de negocio que condicionan fuertemente la estructura macro inicial:            
    * **UC1 - Sondear y escanear correos para agregar reservas automáticamente:** Núcleo de la propuesta de valor ("único punto de
  verdad"). Ingesta masiva y asíncrona de casillas personales con ventana estricta de tiempo.                                     
    * **UC4 - Visualizar reservas agrupadas por viaje:** Camino crítico de lectura del usuario final; condiciona directamente     
  disponibilidad, escalabilidad y latencia del dashboard.                                                                         
    * **UC9 - Obtener detalles, actualizaciones y cancelaciones desde terceros por API:** Ingesta externa mediante integración    
  síncrona/asíncrona con aerolíneas, hoteles y rentadoras.                                                                        
                                                                                                                                  
    *(Los casos de uso UC2, UC3, UC5, UC6, UC7 y UC8 se apoyan sobre las estructuras definidas por estos tres y se refinan en     
  iteraciones posteriores).*                                                                                                      
                                                                                                                                  
    #### Atributos de Calidad Prioritarios (Primary Drivers: Alta Importancia / Alta Dificultad)                                  
    Seleccionados a partir del *Utility Tree* para guiar las primeras decisiones de diseño ("*let risk be your guide*"):          
    * **QA-1 [Rendimiento - Frescura de datos] (H, H):** Las actualizaciones externas de viaje deben reflejarse en la aplicación  
  en menos de 5 minutos desde su generación.                                                                                      
    * **QA-4 [Disponibilidad - Uptime global] (H, H):** Tolerancia máxima de 5 minutos de inactividad no planificada al mes (SLA  
  de ≈ 99,988 % de disponibilidad) para acceso global continuo.                                                                   
    * **QA-5 [Escalabilidad - Picos masivos] (H, H):** Capacidad para operar con una base de 15 millones de cuentas, 2 millones de
  usuarios activos semanales y soportar aumentos abruptos de carga (5×) ante disrupciones climáticas o masivas sin degradar       
  latencia.                                                                                                                       
    * **QA-6 [Seguridad - Acceso a correos] (H, H):** 100 % de accesos no autorizados a credenciales o casillas de correo         
  rechazados y auditados; 0 correos o tokens personales expuestos.                                                                
                                                                                                                                  
    *(Los drivers QA-2, QA-3, QA-7, QA-8, QA-9, QA-10 y QA-11 quedan registrados en el backlog para ser abordados en las          
  iteraciones siguientes).*                                                                                                       
                                                                                                                                  
    #### Restricciones (Constraints — Innegociables)                                                                              
    * **CON-1:** La interfaz debe estar centrada en el viaje y ser accesible vía web y dispositivos móviles (aprovechando         
  capacidades nativas como GPS).                                                                                                  
    * **CON-2:** Integración obligatoria mediante APIs estándar con sistemas de viajes de terceros (intercambios de aerolíneas,   
  hoteles, rentadoras).                                                                                                           
    * **CON-3:** Interoperabilidad requerida con proveedores de correo electrónico (para escaneo) y redes sociales (para compartir
  itinerarios).
    * **CON-4:** Preparación arquitectónica para operar en el mercado internacional multirregión.
    * **CON-5:** El acceso al correo de los usuarios exige consentimiento y autorización explícita (OAuth con permisos mínimos de 
  lectura).
  
    #### Preocupaciones Arquitectónicas (Architectural Concerns — Transversales)
    * **CRN-1:** Establecer la estructura general del sistema (descomposición inicial de módulos y servicios).
    * **CRN-2:** Aislamiento estricto de las consultas analíticas pesadas (equipo de datos/monetización) para evitar la           
  degradación del panel transaccional de usuarios.
    * **CRN-3:** Resiliencia y manejo de fallas/latencia ante la heterogeneidad y caídas de APIs de terceros y proveedores de     
  correo.
    * **CRN-4:** Custodia y protección de datos personales sensibles y almacenamiento seguro de credenciales/tokens de acceso.    
  
    ---
  
    ### 4. Estado Inicial del Design Backlog
    Todos los requerimientos funcionales (UC), atributos de calidad (QA), restricciones (CON) y preocupaciones (CRN) ingresan al  
  *design backlog* en la columna **Not Yet Addressed**.