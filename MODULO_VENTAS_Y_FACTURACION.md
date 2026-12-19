# Módulo de Ventas y Facturación

Documentación de la interfaz, flujo operativo, reglas de negocio y atajos de teclado para la pantalla principal de ventas.

## 1. Estructura de la Interfaz (4 Secciones)
La vista de ventas está dividida en cuatro áreas funcionales:
1. **Sección Superior (Totales):** Panel compacto que muestra el total y detalle general de la factura en curso.
2. **Sección Superior Izquierda (Cliente):**
   * Buscador por **número de cédula**.
   * Si el cliente **existe**, carga y muestra sus datos automáticamente debajo del buscador.
   * Si el cliente **no existe**, abre un modal para registrar al nuevo cliente.
   * Incluye acceso a un **modal de catálogo** para buscar clientes registrados por nombre u otros criterios.
3. **Sección de Productos y Detalle de Venta:**
   * Buscador de productos por **código de barras** o **código de producto**.
   * Modal para buscar productos por nombre o descripción.
   * **Validación de Cantidad y Decimales:** Antes de agregar el ítem al detalle, el sistema pregunta la cantidad. Respeta la configuración de la ficha del producto (unidad, kilo/quileado, paquete, bulto):
     * Si **permite decimales**, habilita ingresar fracciones decimales.
     * Si **no permite decimales**, solo acepta unidades enteras (de uno en uno).
   * **Gestión en el Detalle:** En cada registro agregado es posible modificar la cantidad manualmente o eliminarlo mediante el botón con la **X roja** ubicada a la derecha de la fila.
4. **Botonera de Control y Facturación (Atajos de Teclado):**
   Ubicada junto al área de búsqueda de productos.

## 2. Botonera de Acciones (Teclas Rápidas)
| Tecla | Acción | Descripción |
| :---: | :--- | :--- |
| **F6** | **Guardar Factura** | Guarda la orden actual como borrador en espera. |
| **F7** | **Limpiar Formulario** | Limpia la factura en pantalla para comenzar una nueva desde cero. |
| **F8** | **Cobrar / Cerrar** | Cierra la factura como cobrada utilizando los métodos de pago disponibles (efectivo Bs, efectivo USD, débito, pago móvil, transferencia, etc.). |
| **F9** | **Factura a Crédito** | Procesa la venta bajo la modalidad de crédito (sujeto a configuración global y permisos de Administrador). |
| **F10** | **Actualizar Precios** | Recalcula automáticamente los precios en pantalla ante cambios en la tasa de cambio o actualizaciones en la base de datos. |
| **F11** | **Consultar Producto** | Abre una consulta rápida de la ficha del producto para visualizar su precio con IVA, monto en bolívares y monto en dólares. |

## 3. Reglas de Facturas Guardadas (Borradores)
* **Límite por Cliente:** El sistema permite **únicamente una (1) factura guardada por cliente**. Un cliente no puede tener múltiples borradores simultáneos.
* **Limpieza Diaria:** Al finalizar el día y pasar a la jornada siguiente, todas las facturas guardadas que quedaron pendientes se notifican al **Administrador** al iniciar sesión para que proceda a anularlas.
* **Anulación por Cajero:** El cajero solo puede anular las facturas que él mismo guardó; nunca las ya emitidas.