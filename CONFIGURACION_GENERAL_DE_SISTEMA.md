# Configuración General del Sistema

Este módulo contiene los parámetros críticos, fiscales y de entorno del sistema de Punto de Venta (POS) y Facturación. Su acceso está estrictamente restringido.

## 1. Acceso Exclusivo (Usuario Root)
* **Propietario:** `Daniel Flores` (usuario Root / Superusuario).
* **Visibilidad:** Este usuario está oculto para todos los demás perfiles, incluidos los Administradores del negocio.
* **Alcance:** Ningún otro rol tiene acceso a esta sección; los parámetros aquí definidos se establecen durante la instalación e implementación inicial del sistema.

## 2. Datos de la Empresa e Identidad
* **Razón Social / Nombre Comercial.**
* **RIF (Registro de Información Fiscal).**
* **Teléfono y Correo Electrónico.**
* **Dirección Fiscal.**
* **Logotipo:** Carga de la imagen del negocio para documentos y vista del sistema.

## 3. Parámetros Fiscales y de Facturación
* **IVA:** Activación/desactivación del cobro de IVA y configuración de la alícuota correspondiente.
* **IGTF:** Configuración del impuesto aplicable a pagos en divisas (dólares).
* **Codificación de Facturas:** Definición del formato de numeración, incluyendo:
  * Prefijos (ejemplo: `FAC`).
  * Inclusión del año.
  * Uso de separadores (guiones, etc.).

## 4. Reglas Operativas Globales
* **Habilitación de Crédito:** Interruptor global que determina si el sistema permite trabajar con facturación a crédito.
  * *Nota:* Si esta opción está desactivada, **ningún usuario** (ni siquiera el Administrador) podrá emitir facturas a crédito.
* **Permisos de Facturación para Cajeros:** Define si los cajeros tienen permitido emitir facturas finales o únicamente guardar borradores en espera.
* **Alerta de Vencimiento de Crédito:** Configuración del margen de días de anticipación (ej. 2 o 3 días antes del vencimiento) para notificar a los administradores sobre facturas a crédito próximas a vencer.

## 5. Configuración de Impresoras (Setting de Impresoras)
Este apartado es gestionado por el **Administrador**:
* **Impresión Inmediata:** Activación o desactivación de la impresión automática en etiquetadora/impresora térmica al facturar.
* **Impresoras en Red:** Posibilidad de configurar una impresora compartida en la red local.
* **Comportamiento según permisos:**
  * Si el cajero tiene permitido facturar y cuenta con impresora configurada, el sistema emite el ticket automáticamente.
  * Si el cajero **no** tiene permitido facturar, el sistema no imprime nada; solo guarda la factura en espera y abre una nueva orden.