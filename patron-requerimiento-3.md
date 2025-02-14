### Documentación de patrones

Requerimiento | RF-005 - Consulta de Publicaciones
-- | --
Patrón utilizado | Aggregator (Agregador)
Justificación | El patrón agregador es adecuado en este caso porque: <br> * Reduce la carga del cliente, ya que no necesita conocer los endpoints de cada servicio ni gestionar múltiples llamadas. <br> * Mejora la consistencia al centralizar la validación y combinación de datos. <br> * Facilita la evolución del sistema, ya que los cambios en la estructura de datos o servicios pueden manejarse internamente en el agregador sin afectar a los clientes. <br> * Optimiza la experiencia del usuario, al presentar toda la información en una sola respuesta en lugar de requerir múltiples consultas.
AC favorecidos | * **Mantenibilidad:** Reduce el acoplamiento entre el cliente y los servicios. <br> * **Usabilidad:** Ofrece una API más sencilla para el cliente. Adicionalmente asegura que la información se recupere y se presente de manera homogénea. <br> * **Escalabilidad:** Permite optimizar las consultas sin afectar a los clientes.
AC desfavorecidos | * **Rendimiento:** Puede incrementar la latencia debido a la necesidad de realizar múltiples consultas antes de responder.<br> * **Disponibilidad:** Si el agregador falla o alguna de los microservicios involucrados, la funcionalidad de consulta se verá afectada.<br> * Testeabilidad: Introduce un punto adicional de procesamiento que debe ser testeado.
Componentes involucrados | * Gestión de Usuarios (`User`) <br> * Gestión de Trayectos (`Route`) <br> * Gestión de Publicaciones (`Post`) <br> * Gestión de Ofertas (`Offer`) <br> * Gestión de Utilidades (`Score`)


