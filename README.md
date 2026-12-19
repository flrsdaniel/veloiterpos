# Veloiter POS — Documentación Técnica

Índice oficial de documentación para consulta de **Veloiter POS** (sistema comercial de Punto de Venta y Facturación).  
Todos los derechos reservados © 2026 Daniel Flores.

---

## 🧭 Guía para Agentes de IA (`raw`)

Base URL del repositorio público (rama `main`):
`https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/`

Antes de responder cualquier consulta sobre reglas de negocio, permisos, estados de venta, configuración o uso del sistema, consulta primero este índice y descarga **solo** el archivo `.md` necesario.

---

## 📚 Documentos Principales (Módulos y Reglas)

| Archivo | Descripción | Enlace Raw |
| :--- | :--- | :--- |
| **`CONFIGURACION_GENERAL_DE_SISTEMA.md`** | Parámetros críticos (Root/Daniel Flores), empresa, IVA, IGTF, codificación de facturas, crédito global, alerta de vencimiento e impresoras. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/CONFIGURACION_GENERAL_DE_SISTEMA.md) |
| **`ROLES_Y_PERSISOS_DE_SISTEMA.md`** | Niveles de acceso (Root, Administrador, Cajero/Vendedor), control de tasa BCV, anulaciones y alertas matutinas. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/ROLES_Y_PERSISOS_DE_SISTEMA.md) |
| **`MODULO_VENTAS_Y_FACTURACION.md`** | Interfaz de ventas (4 secciones), validación de decimales, atajos de teclado (`F6`–`F11`) y reglas de borradores guardados. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/MODULO_VENTAS_Y_FACTURACION.md) |
| **`ESTADOS_VENTA.md`** | Máquina de estados de ventas (`1` Guardada a `5` Anulada), transiciones válidas, efectos sobre stock y diagramas. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/ESTADOS_VENTA.md) |
| **`AYUDA_SISTEMA.md`** | Guías paso a paso: venta contado/crédito, apertura/cierre de caja, toma de inventario, gastos, contraseña y NC/ND. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/AYUDA_SISTEMA.md) |

---

## 🛠️ Documentación Técnica y Operativa

| Archivo | Descripción | Enlace Raw |
| :--- | :--- | :--- |
| **`ESTRUCTURE.md`** | Árbol completo de directorios y archivos del proyecto (`routes/`, `services/`, `public/`, `tools/`, etc.). | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/ESTRUCTURE.md) |
| **`NOTAS.md`** | Estado actual del proyecto, funcionalidades implementadas, configuración de crédito activa y archivos clave. | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/NOTAS.md) |
| **`RESET.md`** | Comando Docker para reinicialización del sistema (`reset.service`). | [Raw](https://raw.githubusercontent.com/flrsdaniel/veloiterpos/main/RESET.md) |

---

## 📝 Nota sobre nombres de archivo
* `ROLES_Y_PERSISOS_DE_SISTEMA.md` mantiene el nombre exacto existente en el repositorio (`PERSISOS`) para no romper enlaces.