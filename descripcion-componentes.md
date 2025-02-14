# Descripción componentes

### RF-003 - Crear publicaciones	
Componente | Nombre del componente
-- | --
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | Responsabilidad del componente dentro del sistema/aplicación
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

### RF-004 - Crear ofertas
Componente | Nombre del componente
-- | --
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | Responsabilidad del componente dentro del sistema/aplicación
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

### RF-005 - Consulta de publicaciones	
Componente | Nombre del componente
-- | --
Código/Id del componente | RF005
Tipo | **Tipo de componente:** Servicio
Responsabilidad | El servicio RF-005 - Consulta de Publicaciones es un orquestador que permite a los usuarios consultar sus propias publicaciones junto con las ofertas y trayectos asociados. Este componente no accede directamente a la base de datos, sino que realiza llamados a los servicios `user`, `offer`, `post`, `route` y `score` para obtener la información necesaria. Su principal responsabilidad es combinar los datos de estos servicios y presentarlos de manera ordenada al usuario.
Consideraciones de diseño | * **Desacoplamiento:** Al no acceder a la base de datos, se mantiene la separación de responsabilidades entre servicios, pero puede haber mayor latencia debido a múltiples llamadas en cascada. <br> * **Rendimiento:** La consulta involucra múltiples servicios, lo que puede afectar la latencia y disponibilidad en caso de fallas o demoras en alguno de ellos. <br> * **Gestión de Errores:** Si un servicio falla o responde con datos inconsistentes, el servicio debe manejar estos escenarios sin afectar la experiencia del usuario. <br> * **Autorización y Seguridad:** Se debe garantizar que solo el propietario de la publicación pueda ver sus datos. <br> * Mayor tráfico de red debido a la cantidad de solicitudes necesarias para consolidar la información. <br> * Necesidad de manejar correctamente errores y tiempos de espera de los servicios dependientes.
Integraciones | **Componentes con los que se comunica:** <br>El servicio RF-005 - Consulta de Publicaciones interactúa con los siguientes componentes para recuperar la información necesaria: <br> * **User** (gestión de usuarios y autenticación) <br> * **Offer** (gestión de ofertas) <br> * **Post** (gestión de publicaciones) <br> * **Route** (gestión de trayectos) <br> * **Score** (gestión de utilidades de la oferta) <br> **Protocolo y Tipo de Comunicación:** <br> * **Protocolo:** HTTP sobre RESTful APIs. <br> * **Verbos HTTP:** <br> `GET /users/me: Retorna los datos del usuario al que pertenece el token.` <br> `GET /post/{id}: Obtiene los detalles de la publicación.` <br> `GET /route/{id}: Obtiene el trayecto de la publicación.` <br> `GET /offers?post={postId}: Recupera las ofertas de la publicación.` <br> `GET /score?offer={offerId}: Obtiene la utilidad de la oferta.` <br> * **Tipo de Comunicación:** Sincrónica, mediante solicitudes HTTP directas a cada servicio.

### Score (Utilidad)
Componente | Nombre del componente
-- | --
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | Responsabilidad del componente dentro del sistema/aplicación
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

### Api-Gateway (Ingress)
Componente | Nombre del componente
-- | --
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | Responsabilidad del componente dentro del sistema/aplicación
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

### Base de datos
Componente | Nombre del componente
-- | --
Código/Id del componente | BD
Tipo | **Tipo de componente:** Base de datos
Responsabilidad | La base de datos (PostgreSQL) es un componente centralizado dentro del sistema, encargado de almacenar y gestionar la información de los distintos microservicios: `user`, `offer`, `post`, `route` y `score`. Su responsabilidad principal es garantizar la persistencia de los datos, la consistencia transaccional y el acceso eficiente para cada microservicio, proporcionando una única fuente de verdad dentro del sistema.
Consideraciones de diseño | * **Centralización vs. Autonomía:** Un solo motor de base de datos facilita la administración, pero reduce la independencia de cada microservicio. <br> * **Escalabilidad:** A diferencia de bases de datos distribuidas por servicio, un solo PostgreSQL puede convertirse en un cuello de botella si no se diseña adecuadamente. <br> * **Mantenimiento y Operación:** Requiere estrategias eficientes de respaldo, monitoreo y optimización de consultas para evitar degradación del rendimiento. <br> * **Migraciones de Esquema:** Un solo esquema para múltiples microservicios puede dificultar cambios independientes sin afectar a otros servicios. <br> * Almacenamiento en un solo punto puede representar un riesgo en caso de falla, requiriendo alta disponibilidad y replicación. <br> * Facilita la consistencia de los datos al manejar transacciones de manera centralizada.
Integraciones | **Componentes con los que se comunica:** <br>La base de datos PostgreSQL es accedida por los siguientes microservicios: <br> * **User** (gestión de usuarios y autenticación) <br> * **Offer** (gestión de ofertas) <br> * **Post** (gestión de publicaciones) <br> * **Route** (gestión de trayectos) <br> * **Score** (gestión de utilidades de la oferta) <br> **Protocolo y Tipo de Comunicación:** <br> * **Protocolo:** TCP/IP a través del puerto estándar de PostgreSQL (5432). <br> * **Tipo de Comunicación:** Sincrónica, mediante conexión directa a PostgreSQL desde los microservicios a través de `psycopg2` y `flask_sqlalchemy`.

