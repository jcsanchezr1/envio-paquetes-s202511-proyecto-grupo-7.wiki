# Descripción componentes

### RF-003 - Crear publicaciones	
Componente | Nombre del componente
-- | --
Código/Id del componente | RF003
Tipo | Tipo de componente: servicio
Responsabilidad | El RF-003 es un componente orquestador dentro de la aplicación, encargado de gestionar la creación de publicaciones `Posts` asociadas a rutas de vuelo `Route`. Su principal responsabilidad es coordinar la interacción entre los servicios de `User` (Autenticación), `Routes` (Gestión de Rutas) y `Post` (Gestión de Publicaciones) para garantizar que cada publicación se realice de manera segura, válida y sin duplicaciones. El RF-003 actúa como el intermediario principal en la creación de publicaciones, asegurando que cada solicitud pase por los siguientes procesos: Validación del Usuario, Verificación o Creación de la Ruta (Routes Service), Validación de Publicación (Post Service) y Creación de la Publicación (Post Service). Asegurando que cada solicitud pase por los pasos adecuados, garantizando que solo usuarios válidos puedan crear publicaciones, asegurando que solo se creen publicaciones en rutas existentes o válidas, evitando redundancia en los datos y gestionando respuestas y errores de cada servicio.
Consideraciones de diseño | * **Orquestación Centralizada:** El RF-003 controla la secuencia de validaciones y llamadas a servicios externos. Pero introduce dependencia entre servicios y potenciales cuellos de botella. <br> * **Dependencia de Múltiples Servicios:** RF-003 depende de User, Routes y Post. Esto indica que requiere alta disponibilidad de estos servicios y manejo eficiente de fallos. <br> * **Consistencia en los datos:** Se previenen publicaciones duplicadas y rutas inexistentes. <br> * **Aumento en la latencia:** Cada solicitud pasa por varias validaciones antes de completarse. * **Autorización y Seguridad:** Se debe garantizar que solo el propietario de la publicación pueda ver sus datos.
Integraciones | **Componentes con los que se Comunica:** <br> * **User**: Validar que el token sea valido y obtiene la información del usuario autenticado. <br> * **Routes**: Verificar que la ruta asociada a la publicación sea válida, Se puede crear la ruta o se puede obtener la ruta. <br> * **Post**: Crear la publicación después de validar la autenticidad del usuario y la existencia de la ruta.  <br><br> **Protocolos Utilizados**: <br> * **User**: HTTP (REST) <br> * **Routes**: HTTP (REST) <br> * **Post**: HTTP (REST) <br><br> **Verbos HTTP Utilizados**: <br> * Componente: User: Endpoint: /users/me Verbo GET <br> * Componente: Route: Endpoint: /routes?flight Verbo GET <br> * Componente: Route: Endpoint: /routes Verbo Post  <br> *  Componente: Route: Endpoint: /routes Verbo Delete  <br> *  Componente: Post: Endpoint: /posts??route={{ROUTE_ID}}&owner=me/ Verbo Get   <br> *  Componente: Post: Endpoint: /posts  Verbo Post  <br> <br> **Tipo de Comunicación**: <br> * Comunicación Sincrónica: Todas las interacciones entre RF-003 y los servicios `User`, `Routes`, `Post` se realizan a través de HTTP REST en un esquema sincrónico.
 
 
### RF-004 - Crear ofertas
Componente | Nombre del componente
-- | --
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | 
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

### RF-005 - Consulta de publicaciones	
Componente | Nombre del componente
-- | --
Código/Id del componente | RF005
Tipo | **Tipo de componente:** Servicio
Responsabilidad | El servicio RF-005 - Consulta de Publicaciones es un orquestador que permite a los usuarios consultar sus propias publicaciones junto con las ofertas y trayectos asociados. Este componente no accede directamente a la base de datos, sino que realiza llamados a los servicios `user`, `offer`, `post`, `route` y `score` para obtener la información necesaria. Su principal responsabilidad es combinar los datos de estos servicios y presentarlos de manera ordenada al usuario.
Consideraciones de diseño | * **Desacoplamiento:** Al no acceder a la base de datos, se mantiene la separación de responsabilidades entre servicios, pero puede haber mayor latencia debido a múltiples llamadas en cascada. <br> * **Rendimiento:** La consulta involucra múltiples servicios, lo que puede afectar la latencia y disponibilidad en caso de fallas o demoras en alguno de ellos. <br> * **Gestión de Errores:** Si un servicio falla o responde con datos inconsistentes, el servicio debe manejar estos escenarios sin afectar la experiencia del usuario. <br> * **Autorización y Seguridad:** Se debe garantizar que solo el propietario de la publicación pueda ver sus datos. <br> * Mayor tráfico de red debido a la cantidad de solicitudes necesarias para consolidar la información. <br> * Necesidad de manejar correctamente errores y tiempos de espera de los servicios dependientes.
Integraciones | **Componentes con los que se comunica:** <br>El servicio RF-005 - Consulta de Publicaciones interactúa con los siguientes componentes para recuperar la información necesaria: <br> * **User** (gestión de usuarios y autenticación) <br> * **Offer** (gestión de ofertas) <br> * **Post** (gestión de publicaciones) <br> * **Route** (gestión de trayectos) <br> * **Score** (gestión de utilidades de la oferta) <br> **Protocolo y Tipo de Comunicación:** <br> * **Protocolo:** HTTP sobre RESTful APIs. <br> * **Verbos HTTP:** <br> `GET /users/me: Retorna los datos del usuario al que pertenece el token.` <br> `GET /posts/{id}: Obtiene los detalles de la publicación.` <br> `GET /routes/{id}: Obtiene el trayecto de la publicación.` <br> `GET /offers?post={postId}: Recupera las ofertas de la publicación.` <br> `GET /score?offer={offerId}: Obtiene la utilidad de la oferta.` <br> * **Tipo de Comunicación:** Sincrónica, mediante solicitudes HTTP directas a cada servicio.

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
Código/Id del componente | API Gateway (Ingress)
Tipo | Tipo de componente: Red / Enrutamiento
Responsabilidad | REl API Gateway (Ingress) es una parte esencial de la red y la seguridad dentro del clúster de Kubernetes, encargada de exponer y gestionar el acceso externo a los servicios internos del sistema. Su función principal es permitir que los clientes externos se comuniquen con los microservicios de manera controlada, garantizando el enrutamiento, la autenticación, la autorización y el balanceo de carga. <br> <br>  * Exponer los microservicios internos del clúster de Kubernetes al exterior. <br>  * Gestionar el tráfico HTTP y HTTPS para los servicios internos. <br>  * Enrutar peticiones a los microservicios `Post`, Offer, Route, User, RF-003, RF-004 y RF-005 según las rutas definidas.
Consideraciones de diseño | <br>  * **Centralización**: Un solo punto de entrada facilita el control y seguridad.  <br>  * **Seguridad**: Permite autenticación y autorización centralizadas. <br>  * **Mantenimiento**: Separa las preocupaciones de red de los servicios internos. <br>  * **Introduce Latencia Adicional**: Al actuar como intermediario, cada petición sufre un ligero retraso.
Integraciones | **Componentes con los que se Comunica:** <br> *RF--003 <br> *RF--004 <br> *RF--005 <br> *Offer <br> *Route <br> *Post <br> *User <br><br> **Protocolos Utilizados**: <br> *`HTTP / HTTPS (REST)`: Comunicación con clientes y servicios internos. <br> <br>  **Verbos HTTP Utilizados:** * <br> **Ruta de Ingress** `/posts/* ` **Microservicio**: `Post` **Verbo HTTP**  `GET, POST, DELETE` <br> **Ruta de Ingress** `/offers/* ` **Microservicio**: `Offer` **Verbo HTTP**  `GET, POST, DELETE` <br> **Ruta de Ingress** `/routes/* ` **Microservicio**: `Route` **Verbo HTTP**  `GET, POST, DELETE` <br>  **Ruta de Ingress** `/users/* ` **Microservicio**: `User` **Verbo HTTP**  `GET, POST, DELETE` <br>  **Ruta de Ingress** `/rf003/posts ` **Microservicio**:`RF-003` **Verbo HTTP**  `POST` <br>  **Ruta de Ingress** `/rf004/posts/{id}/offers` **Microservicio**: `RF-004` **Verbo HTTP**  `POST` <br>  **Ruta de Ingress** `/rf005/posts/{id}` **Microservicio**: `RF-005` **Verbo HTTP**  `GET` <br> <br>  **Tipo de Comunicación**: <br> Comunicación Síncrona

### Base de datos
Componente | Nombre del componente
-- | --
Código/Id del componente | BD
Tipo | **Tipo de componente:** Base de datos
Responsabilidad | La base de datos (PostgreSQL) es un componente centralizado dentro del sistema, encargado de almacenar y gestionar la información de los distintos microservicios: `user`, `offer`, `post`, `route` y `score`. Su responsabilidad principal es garantizar la persistencia de los datos, la consistencia transaccional y el acceso eficiente para cada microservicio, proporcionando una única fuente de verdad dentro del sistema.
Consideraciones de diseño | * **Centralización vs. Autonomía:** Un solo motor de base de datos facilita la administración, pero reduce la independencia de cada microservicio. <br> * **Escalabilidad:** A diferencia de bases de datos distribuidas por servicio, un solo PostgreSQL puede convertirse en un cuello de botella si no se diseña adecuadamente. <br> * **Mantenimiento y Operación:** Requiere estrategias eficientes de respaldo, monitoreo y optimización de consultas para evitar degradación del rendimiento. <br> * **Migraciones de Esquema:** Un solo esquema para múltiples microservicios puede dificultar cambios independientes sin afectar a otros servicios. <br> * Almacenamiento en un solo punto puede representar un riesgo en caso de falla, requiriendo alta disponibilidad y replicación. <br> * Facilita la consistencia de los datos al manejar transacciones de manera centralizada.
Integraciones | **Componentes con los que se comunica:** <br>La base de datos PostgreSQL es accedida por los siguientes microservicios: <br> * **User** (gestión de usuarios y autenticación) <br> * **Offer** (gestión de ofertas) <br> * **Post** (gestión de publicaciones) <br> * **Route** (gestión de trayectos) <br> * **Score** (gestión de utilidades de la oferta) <br> **Protocolo y Tipo de Comunicación:** <br> * **Protocolo:** TCP/IP a través del puerto estándar de PostgreSQL (5432). <br> * **Tipo de Comunicación:** Sincrónica, mediante conexión directa a PostgreSQL desde los microservicios a través de `psycopg2` y `flask_sqlalchemy`.

