# CU01 - Gestionar productos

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

## Flujo

| **Paso** | **Actor**                | **Sistema**                               |
|----------|--------------------------|-------------------------------------------|
| 1        | Admin: Ingresa al módulo de gestión de productos. | Carga la lista de productos existentes.  |
| 2        | Admin: Selecciona agregar/editar/eliminar producto. | Procesa la acción seleccionada.         |
| 3        | Admin: Ingresa los datos necesarios y confirma. | Actualiza el inventario en la base de datos. |
| 4        | Admin: Recibe confirmación. | Muestra el mensaje de éxito o error.     |
