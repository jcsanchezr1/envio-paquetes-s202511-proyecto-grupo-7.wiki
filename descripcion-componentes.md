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
Código/Id del componente | Debe aparecer en el diagrama
Tipo | Tipo de componente: base de datos, servicio, almacenamiento, etc
Responsabilidad | Responsabilidad del componente dentro del sistema/aplicación
Consideraciones de diseño | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
Integraciones | Con cuáles componentes se comunica, protocolos, verbos, tipo de comunicación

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

