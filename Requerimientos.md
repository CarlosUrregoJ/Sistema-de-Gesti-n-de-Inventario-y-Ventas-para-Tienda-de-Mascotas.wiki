# Requerimientos del Proyecto

## Requerimientos Funcionales

| **Código** | **Descripción**                                                                                   | **Rol**      | **Usuario Funcional**                   |
|------------|---------------------------------------------------------------------------------------------------|--------------|----------------------------------------|
| **CF-01**  | Permitir la entrada de nuevos productos en el inventario.                                         | @usuario | Administrador. |
| **CF-02**  | Actualizar la cantidad disponible de productos tras cada venta o reposición.                      | Administrador | Administrador que actualizan inventario después de transacciones. |
| **CF-03**  | Notificar cuando el stock de un producto esté por debajo de un umbral definido.                   | Administrador | Administrador que recibe alertas de bajo inventario. |
| **CF-04**  | Permitir la actualización de precios de productos.                                                | Administrador | Administrador que modifica precios de productos. |
| **CF-05**  | Facilitar la creación y aplicación de descuentos o promociones a productos específicos.           | Administrador | Administrador que crea y aplica descuentos. |
| **CF-06**  | Permitir cambios en descripciones, imágenes y características de productos.                       | Administrador | Administrador que actualizan información de productos. |
| **CF-07**  | Proporcionar una interfaz fácil de usar para la edición de información de productos.              | Administrador | Administrador que usan la interfaz para modificar productos. |
| **CF-08**  | Guardar cada transacción de venta.                                                                 | Administrador, Trabajador | Administrador y Trabajador que registran ventas. |
| **CF-09**  | Permitir la consulta del historial de compras por cliente y por mascota.                          | Administrador, Trabajador | Administrador y Trabajador que consultan historial de compras. |
| **CF-10**  | Generar recomendaciones basadas en el historial de compras y preferencias del cliente.             | Administrador, Trabajador | Administrador y Trabajador que ofrecen recomendaciones personalizadas. |
| **CF-11**  | Mostrar una vista general del inventario con actualización en tiempo real.                       | Administrador | Administrador que visualiza el inventario en tiempo real. |
| **CF-12**  | Ofrecer opciones para filtrar y buscar productos específicos en el inventario.                    | Administrador | Administrador que buscan y filtran productos. |
| **CF-13**  | Registrar detalles de cada venta, incluyendo cliente, productos y monto total.                    | Administrador, Trabajador | Administrador y Trabajador que documentan ventas. |
| **CF-14**  | Generar informes y resúmenes de ventas para análisis.                                             | Administrador, Trabajador | Administrador y Trabajador que crean informes de ventas. |
| **CF-15**  | Guardar datos de contacto y detalles de las mascotas.                                             | Administrador, Trabajador | Administrador y Trabajador que registran información de clientes y mascotas. |
| **CF-16**  | Proporcionar análisis sobre patrones de compra y gasto.                                           | Administrador | Administrador que analiza patrones de compra. |
| **CF-17**  | Generar facturas detalladas para cada transacción.                                                | Administrador, Trabajador | Administrador y Trabajador que emiten facturas. |
| **CF-18**  | Conservar copias digitales de las facturas para futuras referencias.                              | Administrador, Trabajador | Administrador y Trabajador que almacenan facturas digitalmente. |
| **CF-19**  | Crear y gestionar una cuenta administradora con capacidad para asignar roles y permisos.           | Administrador | Administrador que configuran roles y permisos. |
| **CF-20**  | Permitir la definición de roles como administradores o trabajadores y gestionar sus permisos.     | Administrador | Administrador que definen y ajustan roles y permisos. |

## Requerimientos No Funcionales

| **Código** | **Descripción**                                                                                   | **Rol**      | **Usuario Funcional**                   |
|------------|---------------------------------------------------------------------------------------------------|--------------|----------------------------------------|
| **NF-01**  | Implementar cifrado de datos con PKCE para proteger la información sensible.                     | Administrador, Trabajador | Administrador y Trabajador que aseguran la protección de datos. |
| **NF-02**  | Aplicar protocolos robustos para prevenir accesos no autorizados y brechas de seguridad.           | Administrador | Administrador que garantizan la seguridad del sistema. |
| **NF-03**  | Asegurar que el software opere de manera eficiente, manejando grandes volúmenes de datos sin afectar el rendimiento. | Administrador, Trabajador | Administrador y Trabajador que mantienen la eficiencia operativa. |
| **NF-04**  | Diseñar el sistema para que pueda escalar y manejar un aumento en el número de productos y transacciones. | Administrador, Trabajador | Administrador y Trabajador que escalan el sistema según sea necesario. |
| **NF-05**  | Proveer una interfaz de usuario intuitiva y fácil de usar para todos los usuarios del sistema.    | Administrador, Trabajador | Administrador y Trabajador que facilitan el uso del sistema. |
| **NF-06**  | Ofrecer soporte y documentación para ayudar a los usuarios a comprender y utilizar el sistema eficientemente. | Administrador, Trabajador | Administrador y Trabajador que proveen soporte y documentación. |
| **NF-07**  | Asegurar que el software sea compatible con las plataformas y dispositivos requeridos (e.g., sistemas operativos, navegadores web). | Administrador, Trabajador | Administrador y Trabajador que aseguran la compatibilidad del sistema. |
| **NF-08**  | Facilitar la implementación de actualizaciones y parches para el software.                       | Administrador | Administrador que manejan actualizaciones del software. |
| **NF-09**  | Proveer procedimientos claros para el mantenimiento y resolución de problemas.                   | Administrador, Trabajador | Administrador y Trabajador que realizan mantenimiento y soporte. |
