# Descripción componentes

Componente | Nombre del componente
-- | --
Código/Id del componente | Notification
Tipo | Tipo de componente: Cloud Function (Python - GCP)
Responsabilidad | Procesar eventos de creación de usuarios y tarjetas de crédito/débito recibidos a través de Pub/Sub y enviar notificaciones por correo electrónico para informar al usuario sobre la verificación y creación exitosa de su cuenta o tarjeta.
Consideraciones de diseño | * **Escalabilidad:** Al ser una Cloud Function, se escala automáticamente según la cantidad de eventos recibidos.<br> * **Latencia:** El tiempo de procesamiento puede verse afectado por la cola de mensajes en Pub/Sub. <br> * **Manejo de Errores:** Se deben considerar reintentos en caso de fallos en la entrega del correo o problemas con la conexión a Pub/Sub. <br> * **Seguridad:** Validar la información recibida en el evento para evitar envíos indebidos. <br> * **Costo:** Es fundamental monitorear el uso de la función para optimizar costos según el volumen de notificaciones. Se eligió una Cloud Function porque la carga de estos servicios no es tan concurrente como en otros casos; sin embargo, si la demanda aumentara significativamente, sería recomendable evaluar la migración a un servicio dedicado en una máquina virtual o en un clúster de Kubernetes.
Integraciones | * **Pub/Sub:** Recibe eventos de creación de usuarios y tarjetas de crédito/débito (comunicación asíncrona, protocolo gRPC o HTTP).
