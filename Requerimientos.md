# Requerimientos del Proyecto

## Requerimientos Funcionales

| **Código** | **Descripción**                                                                                   | **Rol**      | **Usuario Funcional**                   |
|------------|---------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------|
| **RQ-01**  | Permitir la entrada de nuevos productos en el inventario.                                         | Administrador            | Administrador. |
| **RQ-02**  | Actualizar la cantidad disponible de productos tras cada venta o reposición.                      | Administrador             | Administrador que actualizan inventario después de transacciones. |
| **RQ-03**  | Notificar cuando el stock de un producto esté por debajo de un umbral definido.                   | Administrador             | Administrador que recibe alertas de bajo inventario. |
| **RQ-04**  | Permitir la actualización de precios de productos.                                                | Administrador            | Administrador que modifica precios de productos. |
| **RQ-05**  | Facilitar la creación con descuentos o promociones en productos específicos.                      | Administrador             | Administrador que crea y aplica descuentos. |
| **RQ-06**  | Permitir cambios en descripciones, imágenes y características de productos.                       | Administrador             | Administrador que actualizan información de productos. |
| **RQ-07**  | Realizar una interfaz fácil de usar para la edición de información de productos.                  | Administrador             | Administrador que usan la interfaz para modificar productos. |
| **RQ-08**  | Guardar cada transacción de venta.                                                                 | Administrador y Trabajador    | Administrador y Trabajador que registran ventas. |
| **RQ-09**  | Permitir la consulta del historial de compras por cliente y por mascota.                          | Administrador y Trabajador     | Administrador y Trabajador que consultan historial de compras. |
| **RQ-10**  | Generar recomendaciones basadas en el historial de compras y preferencias del cliente.            | Administrador y Trabajador     | Administrador y Trabajador que ofrecen recomendaciones personalizadas. |
| **RQ-11**  | Mostrar una vista general del inventario con actualización en tiempo real.                        | Administrador    | Administrador que visualiza el inventario en tiempo real. |
| **RQ-12**  | Permitir filtrar y buscar productos específicos en el inventario.                                 | Administrador            | Administrador que buscan y filtran productos. |
| **RQ-13**  | Registrar detalles de cada venta, incluyendo cliente, productos, fecha y monto total.            |  Administrador y Trabajador | Administrador y Trabajador que documentan ventas. |
| **RQ-14**  | Generar informes de ventas mensuales para análisis.                                               | Administrador y Trabajador     | Administrador y Trabajador que crean informes de ventas. |
| **RQ-15**  | Guardar datos de contacto y detalles de las mascotas.                                             | Administrador y Trabajador   | Administrador y Trabajador que registran información de clientes y mascotas. |
| **RQ-16**  | Generar análisis sobre patrones de compra y gasto de cada cliente.                                | Administrador             | Administrador que analiza patrones de compra. |
| **RQ-17**  | Generar facturas detalladas para cada transacción.                                                | Administrador  y trabajador           | Administrador y Trabajador que emiten facturas. |
| **RQ-18**  | Conservar copias digitales de las facturas para futuras referencias.                              | Administrador y Trabajador   | Administrador y Trabajador que almacenan facturas digitalmente. |
| **RQ-19**  | Enviar copia digital de la factura generada por cliente.                                          | Administrador y Trabajador    | Administrador y Trabajador que envían la factura digitalmente. |
| **RQ-20**  | Crear una cuenta administradora con capacidad para asignar roles y permisos.                      | Administrador           | Administrador que configuran roles y permisos. |
| **RQ-21**  | Permitir la definición de roles como administradores o trabajadores y gestionar sus permisos.     | Administrador          | Administrador que definen y ajustan roles y permisos. |


# Requerimientos No Funcionales

| **Código** | **Descripción**                                                                                   | **Rol**      | **Usuario Funcional**                   |
|------------|---------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------|
| **RNF-01** | Implementar cifrado de datos con PKCE para proteger la información sensible.                      | Administrador y Trabajador   | Administrador y Trabajador que aseguran la protección de datos. |
| **RNF-02** | Aplicar protocolos robustos para prevenir accesos no autorizados y brechas de seguridad.           | Administrador        | Administrador que garantizan la seguridad del sistema. |
| **RNF-03** | Asegurar que el software opere de manera eficiente, manejando grandes volúmenes de datos sin afectar el rendimiento. | Administrador y Trabajador     | Administrador y Trabajador que mantienen la eficiencia operativa. |
| **RNF-04** | Diseñar el sistema para que pueda escalar y manejar un aumento en el número de productos y transacciones. |Administrador y Trabajador    | Administrador y Trabajador que escalan el sistema según sea necesario. |
| **RNF-05** | Proveer una interfaz de usuario intuitiva y fácil de usar para todos los usuarios del sistema.     | Administrador y Trabajador | Administrador y Trabajador que facilitan el uso del sistema. |
| **RNF-06** | Ofrecer soporte y documentación para ayudar a los usuarios a comprender y utilizar el sistema eficientemente. | Administrador y Trabajador   | Administrador y Trabajador que proveen soporte y documentación. |
| **RNF-07** | Asegurar que el software sea compatible con las plataformas y dispositivos requeridos (e.g., sistemas operativos, navegadores web). | Administrador y Trabajador    | Administrador y Trabajador que aseguran la compatibilidad del sistema. |
| **RNF-08** | Facilitar la implementación de actualizaciones y parches para el software.                         | Administrador      | Administrador que manejan actualizaciones del software. |
| **RNF-09** | Proveer procedimientos claros para el mantenimiento y resolución de problemas.                     | Administrador y Trabajador       | Administrador y Trabajador que realizan mantenimiento y soporte. |




