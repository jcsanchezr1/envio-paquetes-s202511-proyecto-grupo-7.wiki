# Descripción componentes

	
Componente | Nombre del componente
-- | --
Código/Id del componente | Credit Card 
Tipo | Tipo de componente: servicio
Responsabilidad | El microservicio **Credit Card** es responsable de gestionar la inscripción y verificación de tarjetas de crédito en el sistema. Sus principales funciones incluyen: <br> 1. Crear una tarjeta de crédito asociada a un usuario y gestionar su estado según la validación de la plataforma de pagos. <br> 2. Almacenar solo información esencial: últimos 4 dígitos, franquicia, token y estado de la tarjeta y datos relevantes de la entidad. <br> 3. Exponer endpoints para registrar, consultar y administrar las tarjetas.
Consideraciones de diseño | * Asegurar que el token de la tarjeta se almacene cifrado para evitar exposición de datos sensibles. <br> * **Consistencia eventual**: Verificar que los estados de las tarjetas se actualicen correctamente al recibir la respuesta del tercero. <br> * **Seguridad**: Manejar de forma segura los datos sensibles de la tarjeta y usar protocolos seguros como HTTPS. <br> * Validación**: Asegurar que solo usuarios autorizados puedan asociar tarjetas y consultar sus propias tarjetas.
Integraciones | **Componentes con los que se Comunica:** <br> * **User**: Validar que el token sea valido y obtiene la información del usuario autenticado. <br> * **True Native**: Credit Card se debe comunicar con (True Native) un sistema de pagos el cual generará un token de la tarjeta. <br> <br> **Protocolos Utilizados**: <br> * **User**: HTTP (REST) <br> * **True Native**: HTTP (REST)<br><br> **Verbos HTTP Utilizados**: <br> * Componente: User: Endpoint: /users/me Verbo GET <br> * Componente: True Native: Endpoint: /native/cards Post <br> Las interacciones entre Credit Card y los servicios `User`, `True Native`, se realizan a través de HTTP REST en un esquema sincrónico.
 

Componente | Nombre del componente
-- | --
Código/Id del componente | Notification
Tipo | Tipo de componente: Cloud Function (Python - GCP)
Responsabilidad | Procesar eventos de creación de usuarios y tarjetas de crédito/débito recibidos a través de Pub/Sub y enviar notificaciones por correo electrónico para informar al usuario sobre la verificación y creación exitosa de su cuenta o tarjeta.
Consideraciones de diseño | * **Escalabilidad:** Al ser una Cloud Function, se escala automáticamente según la cantidad de eventos recibidos.<br> * **Latencia:** El tiempo de procesamiento puede verse afectado por la cola de mensajes en Pub/Sub. <br> * **Manejo de Errores:** Se deben considerar reintentos en caso de fallos en la entrega del correo o problemas con la conexión a Pub/Sub. <br> * **Seguridad:** Validar la información recibida en el evento para evitar envíos indebidos. <br> * **Costo:** Es fundamental monitorear el uso de la función para optimizar costos según el volumen de notificaciones. Se eligió una Cloud Function porque la carga de estos servicios no es tan concurrente como en otros casos; sin embargo, si la demanda aumentara significativamente, sería recomendable evaluar la migración a un servicio dedicado en una máquina virtual o en un clúster de Kubernetes.
Integraciones | * **Pub/Sub:** Recibe eventos de creación de usuarios y tarjetas de crédito/débito (comunicación asíncrona, protocolo gRPC o HTTP).
