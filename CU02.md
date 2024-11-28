# CU02 - Notificar stock bajo

| **Campo**               | **Información**                                                                 |
|--------------------------|---------------------------------------------------------------------------------|
| **Autor**               | @Vinni                                                                          |
| **Nombre**              | Notificar stock bajo                                                           |
| **Descripción**         | El sistema monitorea automáticamente el inventario y genera notificaciones cuando un producto tiene stock bajo. Las notificaciones se envían por correo o se muestran en el panel del administrador. |
| **Datos de salida**     | Notificación generada.                                                         |
| **Actor**               | Administrador                                                                  |
| **Requerimiento base**  | RQ 3                                                                           |
| **Precondiciones**      | Debe haber productos con stock bajo registrados en el inventario.               |
| **Postcondiciones**     | El administrador recibe la notificación correspondiente.                        |

## Flujo

| **Paso** | **Actor**       | **Sistema**                           |
|----------|-----------------|---------------------------------------|
| 1        | Sistema: Monitorea el stock de los productos. | Detecta un producto con stock bajo.  |
| 2        | Sistema: Genera una notificación. | Envía la notificación al administrador. |
| 3        | Admin: Recibe la notificación. | Muestra el detalle del producto afectado. |
