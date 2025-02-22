### Diagrama de secuencia - RF005

[Link Imagen](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/s202511-proyecto-grupo7/blob/main/Imagenes/Entrega2/RF-005-Diagrama_de_Secuencia.png)

![Nube-Diagrama de componentes drawio](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/s202511-proyecto-grupo7/blob/main/Imagenes/Entrega2/RF-005-Diagrama_de_Secuencia.png)

**Nota:** Los componentes `Post`, `Route`, `Offer` y `Score` también realizan solicitudes al servicio `GET /users/me` (con el encabezado Authorization: Bearer token) del componente de `User` para validar el token de autenticación, lo cuál se implementó en la entrega 1. Sin embargo, se omitió en el diagrama actual para simplificar su interpretación y facilitar una mejor comprensión del requerimiento RF005. En caso de que el servicio (`GET /users/me`) falle en los componentes `Post`, `Route`, `Offer` o `Score`, el servicio correspondiente al requerimiento RF005 devolverá dichos errores al cliente (401, 403).