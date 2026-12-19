# Roles, Permisos y Seguridad

El sistema maneja tres niveles de acceso bien diferenciados para garantizar el control administrativo y la integridad de la facturación.

## 1. Root / Superusuario (`Daniel Flores`)
* Usuario maestro y oculto para el resto de la organización.
* Único con acceso al módulo de **Configuración General del Sistema** (datos fiscales, logos, alícuotas, codificación de facturas y activación global de crédito).
* Encargado de la instalación inicial y creación de los usuarios administradores principales.

## 2. Administrador
Responsable de la gestión operativa diaria del negocio.
* **Gestión de Usuarios:** Puede crear y administrar usuarios para el sistema desde el módulo de *Settings > Usuarios*.
* **Facturación Completa:** Acceso total al módulo de facturación, incluyendo **facturación a crédito** (siempre y cuando el crédito esté habilitado globalmente por el usuario Root).
* **Control de Tasa de Cambio (BCV):** Único rol autorizado para actualizar la tasa de cambio haciendo clic en el botón del **BCV** (junto al botón de guardar). Puede actualizarla de dos formas:
  * **Automática:** Consultando directamente al Banco Central mediante API.
  * **Manual:** Ingresando el valor manualmente.
* **Anulaciones:** Único rol autorizado para **anular facturas emitidas**.
* **Impresoras:** Configura la impresión inmediata y las impresoras locales o en red.
* **Alertas Matutinas (al iniciar sesión):**
  1. **Facturas guardadas del día anterior:** Notificación con el listado de borradores pendientes de la jornada previa para proceder a anularlos.
  2. **Facturas a crédito por vencer:** Alerta con los documentos próximos a vencerse según el margen de días configurado (ej. 2 o 3 días antes).

## 3. Cajero / Vendedor
Rol restringido únicamente a la operación de ventas.
* **Menú Limitado:** Al iniciar sesión solo visualiza:
  * *Ventas* (carrito de ventas).
  * *Registro de ventas*.
  * *Cerrar sesión*.
* **Tasa de Cambio:** Solo en modo **consulta** (no puede modificarla ni consultar la API del BCV).
* **Facturación y Guardado:**
  * Si tiene permiso para facturar, puede cerrar ventas e imprimir tickets.
  * Si no tiene permiso, solo puede guardar la factura en espera para su posterior cobro/emisión.
* **Restricción de Anulaciones:**
  * **NO puede anular facturas emitidas** (acción exclusiva del Administrador).
  * **SÍ puede anular** únicamente las facturas que él mismo haya guardado como borrador.