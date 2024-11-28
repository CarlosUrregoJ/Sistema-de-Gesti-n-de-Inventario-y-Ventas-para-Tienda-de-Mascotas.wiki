## Casos de Uso
## Casos de Uso

| Código                          | Nombre corto                                  | Prioridad |
|---------------------------------|----------------------------------------------|-----------|
| [CU01](#cu01---gestionar-productos) | Gestionar productos                          | Alta      |
| [CU02](#cu02---notificar-stock-bajo) | Notificar stock bajo                         | Media     |
| [CU03](#cu03---administrar-descuentospromociones) | Administrar descuentos/promociones          | Baja      |
| [CU04](#cu04---consultar-historial-de-compras) | Consultar historial de compras              | Media     |
| [CU05](#cu05---generar-recomendaciones) | Generar recomendaciones                      | Alta      |
| [CU06](#cu06---mostrar-inventario-en-tiempo-real) | Mostrar inventario en tiempo real            | Alta      |
| [CU07](#cu07---filtrar-y-buscar-productos) | Filtrar y buscar productos                   | Media     |
| [CU08](#cu08---registrar-y-analizar-ventas) | Registrar y analizar ventas                  | Alta      |
| [CU09](#cu09---gestionar-datos-de-clientes-y-mascotas) | Gestionar datos de clientes y mascotas       | Baja      |
| [CU10](#cu10---administrar-roles-y-permisos) | Administrar roles y permisos                 | Media     |

---

### CU01 - Gestionar productos

| **Campo**               | **Información**                                                                 |
|--------------------------|---------------------------------------------------------------------------------|
| **Autor**               | @Vinni                                                                          |
| **Nombre**              | Gestionar productos                                                            |
| **Descripción**         | El administrador puede agregar, modificar, eliminar o consultar productos en el inventario. Esto incluye ingresar información como nombre, precio, cantidad y descripción. |
| **Datos de salida**     | Actualización del inventario.                                                  |
| **Actor**               | Administrador                                                                  |
| **Requerimiento base**  | RQ 2                                                                           |
| **Precondiciones**      | El administrador debe estar autenticado en el sistema.                         |
| **Postcondiciones**     | Los cambios realizados se reflejan en el inventario de forma inmediata.         |

---

### CU02 - Notificar stock bajo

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

