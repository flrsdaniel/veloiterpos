# Ayuda del Sistema — Veloiter POS

## Módulos detectados
- categorias, clientes, compras, gastos, inventario, licencia,
  proveedores, registro-ventas, reportes, settings-*, ventas

## ¿Cómo registrar una venta de contado?
1. Ve al módulo **Ventas** en el menú superior.
2. Escanea o busca el producto con el lector de código de barras.
3. Si el producto permite decimales, ajusta la cantidad (ej. 0.5 kg).
4. Selecciona el cliente (o deja "Consumidor Final").
5. Presiona **F8** o el botón **Facturar**.
6. En el modal de pago elige el método (Efectivo, Pago Móvil, Transferencia, Cashea).
7. Si es efectivo, ingresa el monto recibido para calcular el cambio.
8. Si es Pago Móvil/Transferencia, ingresa el número de referencia (obligatorio).
9. Presiona **Confirmar Cobro**. La factura se imprime automáticamente.

## ¿Cómo registrar una venta a crédito?
1. Sigue los pasos 1-5 de una venta de contado.
2. En el modal de pago elige **Crédito**.
3. Aparecerá el modal de **Autorización de Administrador**.
4. Pide al administrador que seleccione su usuario e ingrese su contraseña.
5. Confirma. La factura queda en el módulo **Registro de Ventas** como crédito pendiente.

## ¿Cómo abrir la caja?
1. Al iniciar sesión, si no tienes caja abierta, aparece el modal **Abrir Caja**.
2. Selecciona una caja disponible de la lista.
3. Ingresa el fondo inicial en Bolívares y en Dólares.
4. Presiona **Abrir Caja**. Mientras esté abierta, ningún otro cajero puede usarla.

## ¿Cómo cerrar la caja?
1. Ve al menú **Sesiones de Caja** → botón **Cerrar Caja**.
2. Revisa el resumen del turno (facturas, total USD/Bs., IVA, IGTF).
3. Ingresa el efectivo contado en Bs. y en USD.
4. El sistema calcula las diferencias automáticamente.
5. Selecciona a quién entregas el efectivo (opcional).
6. Presiona **Cerrar Caja**.

## ¿Cómo hacer una toma de inventario?
1. Ve al módulo **Inventario** → **Toma de Inventario**.
2. Escribe una observación (obligatoria) del motivo del conteo.
3. Busca cada producto e ingresa la **cantidad real contada**.
4. Presiona **Guardar Ajustes**. El sistema ajusta las diferencias.
5. Puedes ver el historial en **Historial de Tomas**.

## ¿Cómo registrar un gasto?
1. Ve al módulo **Gastos** → **Nuevo Gasto**.
2. Selecciona fecha, categoría y descripción.
3. Ingresa monto USD y tasa; el monto Bs. se calcula solo.
4. Elige método de pago y tipo de gasto.
5. Presiona **Guardar Gasto**.

## ¿Cómo cambiar la contraseña?
1. Haz clic en tu nombre en la barra superior → **Cambiar Contraseña**.
2. Ingresa tu contraseña actual.
3. Ingresa y repite la nueva (mínimo 4 caracteres).
4. Presiona **Cambiar Contraseña**.

## ¿Cómo emitir una Nota de Crédito o Débito?
1. Ve a **Registro de Ventas**, ubica la factura afectada.
2. Presiona el botón **Nota** (NC/ND).
3. Elige tipo (Crédito reduce, Débito aumenta).
4. Selecciona motivo y ajusta las líneas de producto.
5. Presiona **Emitir Nota**. Se numera independientemente.