# Test Plan - Sistema de Gestión de Inventario para Tienda de Mascotas

## 1. Alcance

Las pruebas incluyen la gestión de productos, ventas, clientes, mascotas y facturación.

## 2. Estrategia de Pruebas

Las pruebas cubren pruebas funcionales y no funcionales, dividiendo las pruebas en unitarias, integración y de sistema.

## 3. Casos de Uso y Casos de Prueba

| **Caso de Uso (CU)** | **Nombre del Caso de Prueba (CP)** | **Descripción del Caso de Prueba**                                                  | **Entradas**                                       | **Resultados esperados**                                        |
|----------------------|-----------------------------------|-----------------------------------------------------------------------------------|--------------------------------------------------|----------------------------------------------------------------|
| CU01                 | CP01: Agregar producto a inventario| Verificar que un administrador pueda agregar un nuevo producto al inventario.      | Datos del producto: nombre, precio, categoría, cantidad | El producto se agrega al inventario y aparece en el listado.    |
| CU02                 | CP02: Actualizar cantidad de productos | Validar que se puede actualizar la cantidad de un producto tras una venta o reposición. | ID del producto, nueva cantidad                  | La cantidad se actualiza correctamente en el inventario.        |
| CU03                 | CP03: Notificar stock bajo          | Probar que se genere una notificación cuando el stock de un producto esté por debajo del umbral. | Umbral de stock, cantidad actual               | Se recibe una notificación de bajo stock.                       |
| CU04                 | CP04: Actualizar precio de productos | Verificar que el administrador pueda cambiar el precio de un producto.             | ID del producto, nuevo precio                      | El precio se actualiza y refleja en el inventario.              |
| CU05                 | CP05: Crear descuentos/promociones | Validar la creación de promociones con descuentos para productos específicos.       | ID del producto, porcentaje de descuento            | El descuento se aplica y se muestra en la interfaz.             |
| CU06                 | CP06: Cambiar información de productos | Probar la modificación de la información de productos (nombre, descripción, imágenes). | ID del producto, nueva información                 | La información del producto se actualiza correctamente.         |
| CU07                 | CP07: Consultar historial de compras | Verificar que el trabajador pueda consultar el historial de compras de un cliente o mascota. | ID del cliente o mascota                            | El historial se muestra correctamente.                         |
| CU08                 | CP08: Generar recomendaciones      | Validar que el sistema sugiera productos basados en el historial de compras del cliente. | ID del cliente, historial de compras               | El sistema genera recomendaciones apropiadas.                   |
| CU09                 | CP09: Ver inventario en tiempo real | Probar que el inventario se actualiza en tiempo real tras cada transacción.         | Datos del inventario, transacción                  | El inventario refleja la transacción en tiempo real.            |
| CU10                 | CP10: Filtrar y buscar productos    | Validar la capacidad de buscar productos por nombre, categoría, o cantidad.        | Filtros de búsqueda                                | Se muestran productos que coinciden con los filtros.            |
| CU11                 | CP11: Registrar detalles de venta   | Verificar que cada venta se registre con detalles de productos, cliente, y total.   | Datos de la venta, ID del cliente                  | Los detalles de la venta se guardan correctamente.              |
| CU12                 | CP12: Generar informes de ventas    | Validar que se puedan generar informes de ventas mensuales y exportarlos en formato CSV o PDF. | Intervalo de fechas, filtros de venta            | El informe se genera y se exporta correctamente.                |
| CU13                 | CP13: Guardar datos de clientes y mascotas | Verificar el registro y edición de datos de clientes y sus mascotas.            | Datos del cliente, datos de la mascota             | Los datos del cliente y mascotas se guardan correctamente.      |
| CU14                 | CP14: Crear facturas                | Probar que se generen facturas detalladas para cada venta.                          | Datos de la venta                                  | La factura se genera con los detalles correctos.                |
| CU15                 | CP15: Definir roles y permisos      | Validar que un administrador pueda definir roles y gestionar permisos para usuarios. | Roles, permisos, ID de usuario                     | Los roles y permisos se aplican correctamente.                  |

## 4. Criterios de Aceptación

- Los módulos deben cumplir con los requisitos funcionales especificados.
- Las pruebas unitarias deben tener una tasa de éxito del 100%.
- No se permitirán defectos críticos o altos antes del lanzamiento.

## 5. Criterios de Salida

Las pruebas se considerarán completas cuando todos los casos de prueba estén ejecutados y se cumplan los criterios de aceptación.

## 6. Roles y Responsabilidades

| **Rol**            | **Responsabilidad**                                                      |
|--------------------|--------------------------------------------------------------------------|
| Tester             | Ejecutar casos de prueba y documentar resultados.                        |
| Desarrollador      | Corregir los errores encontrados durante las pruebas.                    |
| Administrador      | Definir roles y permisos en el sistema.                                  |
| Gerente de Proyecto| Monitorear el progreso de las pruebas y garantizar que se cumplan plazos. |

## 7. Herramientas de Prueba

- Sistema de gestión de pruebas: JIRA o similar.
- Sistema de control de versiones: GitHub para gestionar el código del proyecto.


-----------------------------------------------------------------------------------------------------------------------------------------------------


# Plan de Pruebas - Sistema de Gestión de Inventarios para Tienda de Mascotas

## 1. Iniciar Sesión
- **Escenario 1**: Usuario y contraseña correctos
  - **Entrada**: Usuario: `admin`, Contraseña: `correcta`
  - **Resultado esperado**: Acceso concedido, redirigido al panel de control.

- **Escenario 2**: Usuario correcto, contraseña incorrecta
  - **Entrada**: Usuario: `admin`, Contraseña: `incorrecta`
  - **Resultado esperado**: Mensaje de error, no se concede acceso.

- **Escenario 3**: Usuario incorrecto, contraseña correcta
  - **Entrada**: Usuario: `incorrecto`, Contraseña: `correcta`
  - **Resultado esperado**: Mensaje de error, no se concede acceso.

---

## 2. Añadir Producto al Inventario
- **Escenario 1**: Todos los campos llenos correctamente
  - **Entrada**: Datos del producto: `nombre`, `precio`, `categoría`, `cantidad`
  - **Resultado esperado**: Producto agregado exitosamente al inventario.

- **Escenario 2**: Campos faltantes
  - **Entrada**: Algunos campos vacíos
  - **Resultado esperado**: Mensaje de error por campos incompletos.

---

## 3. Actualizar Cantidad de Productos
- **Escenario 1**: Venta realizada o reposición de stock
  - **Entrada**: `ID del producto`, nueva cantidad
  - **Resultado esperado**: Cantidad de producto actualizada correctamente en el inventario.

- **Escenario 2**: `ID de producto no válido`
  - **Entrada**: ID del producto incorrecto
  - **Resultado esperado**: Mensaje de error por ID no encontrado.

---

## 4. Notificación de Stock Bajo
- **Escenario 1**: Cantidad de producto por debajo del umbral
  - **Entrada**: Umbral de stock (`5 unidades`), cantidad actual (`2 unidades`)
  - **Resultado esperado**: Notificación de stock bajo enviada.

---

## 5. Actualizar Precio de Productos
- **Escenario 1**: Cambio de precio correcto
  - **Entrada**: `ID del producto`, nuevo precio
  - **Resultado esperado**: Precio del producto actualizado correctamente.

- **Escenario 2**: Precio no válido
  - **Entrada**: ID del producto, precio en formato incorrecto (ej. texto en vez de número)
  - **Resultado esperado**: Mensaje de error por datos no válidos.

---

## 6. Crear Descuentos/Promociones
- **Escenario 1**: Promoción creada con todos los datos correctos
  - **Entrada**: ID del producto, porcentaje de descuento
  - **Resultado esperado**: Descuento aplicado y visible en la interfaz.

- **Escenario 2**: Campos faltantes en la creación de promoción
  - **Entrada**: Faltan datos en los campos obligatorios
  - **Resultado esperado**: Mensaje de error por datos incompletos.

---

## 7. Consultar Historial de Compras
- **Escenario 1**: Historial de compras accesible
  - **Entrada**: `ID del cliente o mascota`
  - **Resultado esperado**: Historial de compras mostrado correctamente.

---

## 8. Generar Recomendaciones
- **Escenario 1**: Sistema genera recomendaciones basadas en el historial
  - **Entrada**: ID del cliente, historial de compras
  - **Resultado esperado**: Recomendaciones generadas y mostradas.

---

## 9. Mostrar Inventario en Tiempo Real
- **Escenario 1**: Inventario actualizado tras una transacción
  - **Entrada**: Transacción completada
  - **Resultado esperado**: El inventario refleja los cambios en tiempo real.

---

## 10. Filtrar y Buscar Productos
- **Escenario 1**: Filtros aplicados correctamente
  - **Entrada**: `Nombre del producto`, `categoría`, `cantidad`
  - **Resultado esperado**: Productos que coinciden con los filtros se muestran correctamente.

---

## 11. Registrar Detalles de Venta
- **Escenario 1**: Venta registrada con todos los detalles correctos
  - **Entrada**: Datos del cliente, productos, total de la venta
  - **Resultado esperado**: Venta registrada correctamente y reflejada en el historial.

---

## 12. Generar Informes de Ventas
- **Escenario 1**: Informe generado correctamente
  - **Entrada**: Intervalo de fechas y filtros aplicados
  - **Resultado esperado**: Informe de ventas generado y exportado en formato CSV o PDF.

---

## 13. Guardar Datos de Clientes y Mascotas
- **Escenario 1**: Registro de cliente y mascota con todos los datos correctos
  - **Entrada**: `Nombre del cliente`, información de la mascota
  - **Resultado esperado**: Datos del cliente y mascota guardados correctamente.

---

## 14. Crear Facturas
- **Escenario 1**: Factura generada con los detalles de la venta
  - **Entrada**: Datos de la venta
  - **Resultado esperado**: Factura generada correctamente con los detalles de la transacción.

---

## 15. Definir Roles y Permisos
- **Escenario 1**: Roles y permisos aplicados correctamente
  - **Entrada**: `ID del usuario`, rol y permisos asignados
  - **Resultado esperado**: Roles y permisos asignados correctamente.

---

