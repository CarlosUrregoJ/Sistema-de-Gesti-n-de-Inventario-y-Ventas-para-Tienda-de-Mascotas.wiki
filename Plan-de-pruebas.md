# Plan de Pruebas - Sistema de Gestión de Inventario para Tienda de Mascotas

<details>
  <summary>1. Introducción</summary>

Este documento detalla el plan de pruebas para el **Sistema de Gestión de Inventario** de una tienda de mascotas. El objetivo principal del sistema es gestionar eficientemente los productos, ventas, clientes y la facturación. Este plan de pruebas asegura que el sistema cumpla con los requisitos **funcionales** y **no funcionales**, además de identificar y corregir errores antes del despliegue final.

</details>

---

<details>
  <summary>2. Objetivos del Plan de Pruebas</summary>

El objetivo principal del plan de pruebas es verificar que todas las funcionalidades del sistema operen correctamente, asegurando:
- Que los módulos del sistema cumplan con los **requisitos funcionales** especificados.
- Que los componentes del sistema estén **integrados** correctamente y funcionen sin fallos.
- Que el sistema proporcione un **rendimiento óptimo** y cumpla con los requisitos **no funcionales** de seguridad y usabilidad.
- Que todos los defectos y errores críticos se identifiquen y corrijan antes del despliegue.

</details>

---

<details>
  <summary>3. Alcance de las Pruebas</summary>

El plan de pruebas incluye pruebas de:
- **Gestión de Productos**: Agregar, editar, eliminar y actualizar productos en el inventario.
- **Gestión de Ventas**: Registrar ventas, crear promociones, aplicar descuentos, y generar facturas.
- **Gestión de Clientes y Mascotas**: Registrar clientes, consultar historiales de compra y generar recomendaciones.
- **Facturación**: Generar facturas para cada transacción.
- **Roles y Permisos**: Definir roles de usuarios (administradores y trabajadores) y gestionar permisos de acceso.

Las pruebas cubrirán tanto funcionalidades principales como secundarias del sistema.

</details>

---

<details>
  <summary>4. Estrategia de Pruebas</summary>

### 4.1. Tipos de Pruebas
- **Pruebas Unitarias**: Verificar que cada componente individual funcione correctamente (productos, clientes, ventas).
- **Pruebas de Integración**: Asegurar que los módulos interactúen correctamente entre sí (productos actualizados tras una venta).
- **Pruebas de Sistema**: Evaluar el sistema completo, asegurando que todas las funcionalidades se ejecuten según lo esperado.
- **Pruebas de Aceptación del Usuario (UAT)**: Validar que el sistema cumpla con las expectativas del usuario final.
- **Pruebas de Rendimiento**: Evaluar la velocidad y estabilidad del sistema bajo diferentes condiciones de uso.
- **Pruebas de Seguridad**: Asegurar que los datos confidenciales estén protegidos, y se prevengan accesos no autorizados.

### 4.2. Herramientas de Pruebas
- **Sistema de gestión de pruebas**: JIRA o similar.
- **Control de versiones**: GitHub para gestionar y revisar el código fuente.

</details>

---

<details>
  <summary>5. Casos de Uso y Casos de Prueba</summary>

### CU01: Gestión de Productos
- **CP01: Agregar Producto al Inventario**
  - **Descripción:** Verificar que se pueda agregar un nuevo producto con nombre, precio, categoría y cantidad.
  - **Entradas:** Nombre del producto, precio, categoría, cantidad.
  - **Resultado esperado:** El producto se agrega al inventario y aparece en la lista.

- **CP02: Actualizar Producto**
  - **Descripción:** Validar que la información de un producto pueda actualizarse.
  - **Entradas:** ID del producto, nueva cantidad o precio.
  - **Resultado esperado:** La información se actualiza correctamente en el inventario.

- **CP03: Notificación de Stock Bajo**
  - **Descripción:** Verificar que se genere una notificación cuando el stock de un producto esté por debajo de un umbral.
  - **Entradas:** Umbral de stock, cantidad actual.
  - **Resultado esperado:** Se recibe una notificación de stock bajo.

### CU02: Gestión de Ventas
- **CP01: Registrar Venta**
  - **Descripción:** Verificar que el sistema registre una venta con detalles de productos, cliente y total.
  - **Entradas:** Datos del producto, cliente, monto total.
  - **Resultado esperado:** La venta se registra y actualiza el inventario.

- **CP02: Generar Factura**
  - **Descripción:** Verificar que el sistema genere una factura detallada después de cada venta.
  - **Entradas:** Datos de la venta.
  - **Resultado esperado:** La factura se genera con los detalles correctos.

### CU03: Gestión de Clientes y Mascotas
- **CP01: Registrar Cliente y Mascota**
  - **Descripción:** Verificar que los datos del cliente y su mascota se puedan registrar correctamente.
  - **Entradas:** Nombre del cliente, información de la mascota.
  - **Resultado esperado:** Los datos del cliente y su mascota se registran correctamente.

- **CP02: Consultar Historial de Compras**
  - **Descripción:** Verificar que el sistema muestre correctamente el historial de compras de un cliente o mascota.
  - **Entradas:** ID del cliente o mascota.
  - **Resultado esperado:** El historial de compras se muestra correctamente.

</details>

---

<details>
  <summary>6. Criterios de Aceptación</summary>

Para que el sistema sea aceptado:
- Todos los módulos funcionales deben cumplir con los requisitos especificados.
- Los defectos críticos y de alta prioridad deben corregirse antes del lanzamiento.
- Las pruebas unitarias deben lograr una tasa de éxito del 100%.
- Las pruebas de sistema deben tener una tasa de éxito superior al 95%.

</details>

---

<details>
  <summary>7. Criterios de Salida</summary>

Las pruebas se considerarán completas cuando:
- Se ejecuten todos los casos de prueba definidos.
- Se cumplan los criterios de aceptación.
- Los defectos críticos y de alta prioridad estén resueltos.
- El cliente apruebe las pruebas de aceptación de usuario (UAT).

</details>

---

<details>
  <summary>8. Roles y Responsabilidades</summary>

- **Tester:** Ejecutar los casos de prueba, documentar los resultados y reportar defectos.
- **Desarrollador:** Corregir los errores encontrados durante las pruebas.
- **Gerente de Proyecto:** Supervisar el progreso de las pruebas y asegurar que se cumplan los plazos.
- **Administrador:** Definir roles y gestionar permisos de los usuarios en el sistema.

</details>

---

<details>
  <summary>9. Riesgos</summary>

- **Riesgos Técnicos:** Errores en la base de datos o fallos en la integración entre módulos.
- **Riesgos de Rendimiento:** El sistema podría no manejar grandes volúmenes de datos o usuarios simultáneos de manera eficiente.
- **Riesgos de Seguridad:** Acceso no autorizado a datos sensibles.

</details>

---

<details>
  <summary>10. Cronograma de Pruebas</summary>

- **Fase 1:** Pruebas Unitarias – 1 semana.
- **Fase 2:** Pruebas de Integración – 1 semana.
- **Fase 3:** Pruebas de Sistema – 2 semanas.
- **Fase 4:** Pruebas de Aceptación del Usuario – 1 semana.

</details>

---

<details>
  <summary>11. Herramientas</summary>

- **JIRA**: Para la gestión de incidencias y casos de prueba.
- **GitHub**: Para control de versiones y gestión del código.
- **Jenkins**: Para la integración continua y despliegue automatizado.

</details>
