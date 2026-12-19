# Máquina de Estados de Ventas — Veloiter POS

Documentación oficial del flujo de estados de las facturas/ventas del sistema.

**⚠️ IMPORTANTE:** cualquier cambio al flujo de estados debe:
1. Actualizar este documento
2. Actualizar `services/estados.service.js` (constantes)
3. Actualizar los tests manuales de verificación

---

## 📋 Estados

| Código | Nombre | Icono | Descripción | ¿Descuenta stock? |
|--------|--------|-------|-------------|-------------------|
| **1** | Guardada | 🟡 | Factura creada pero no cobrada. Se puede editar. | ❌ NO |
| **2** | Pagada | 🟢 | Factura cobrada en efectivo/punto/transferencia. | ✅ SÍ |
| **3** | Pendiente | 🔵 | Factura a crédito. El cliente pagará después. | ✅ SÍ |
| **4** | Devuelta | 🔴 | Factura devuelta. Los productos vuelven al inventario. | ↩️ Reintegra |
| **5** | Anulada | ⚫ | Factura cancelada. No cuenta como venta. | ❌ NO |

### Cuándo se usa cada estado

- **Estado 1 (Guardada)**: al presionar **F6** (Guardar) en el POS
- **Estado 2 (Pagada)**: al presionar **F8** (Facturar) y confirmar el cobro
- **Estado 3 (Pendiente)**: al presionar **F9** (Crédito) con autorización de admin
- **Estado 4 (Devuelta)**: cuando el admin revierte una venta pagada/pendiente
- **Estado 5 (Anulada)**: cuando el admin cancela una factura guardada

---

## 🔄 Transiciones válidas

| Desde | Hacia | Quién puede | Efecto sobre stock | Requisitos |
|-------|-------|-------------|-------------------|------------|
| **1 → 2** | Guardada → Pagada | admin, cajero (dueño) | 🔻 Descuenta | `metodo_pago` obligatorio |
| **1 → 3** | Guardada → Pendiente | admin, cajero (con autorización) | 🔻 Descuenta | Crédito habilitado + autorización si es cajero |
| **1 → 5** | Guardada → Anulada | **solo admin** | ⚪ Sin efecto | — |
| **2 → 4** | Pagada → Devuelta | **solo admin** | 🔺 Reintegra | — |
| **3 → 2** | Pendiente → Pagada | admin, cajero (dueño) | ⚪ Sin efecto | `metodo_pago` + tasa de pago |
| **3 → 4** | Pendiente → Devuelta | **solo admin** | 🔺 Reintegra | — |
| **4 → *** | Devuelta → cualquiera | ❌ Nadie | ❌ Bloqueado | Estado terminal |
| **5 → *** | Anulada → cualquiera | ❌ Nadie | ❌ Bloqueado | Estado terminal |

### Diagrama de transiciones

```
                    ┌─────────────┐
                    │ 1. Guardada │
                    └──┬───┬───┬──┘
                       │   │   │
            F8 (Facturar)  │   │   Anular (admin)
                       │   │   │
                       ▼   │   ▼
              ┌────────────┐  │  ┌──────────┐
              │ 2. Pagada  │  │  │ 5. Anulada│
              └──────┬─────┘  │  └──────────┘
                     │        │
                     │        │  F9 (autorización admin)
                     │        ▼
                     │  ┌──────────────┐
                     │  │ 3. Pendiente │
                     │  └──────┬───────┘
                     │         │
              Devolver (admin) │  Cobrar (F8)
                     │         │
                     │         │
                     ▼         ▼
                ┌─────────────┐
                │ 4. Devuelta │
                └─────────────┘
                (estado terminal)
```
### Diagrama de transiciones (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> Guardada: F6 (Guardar)
    Guardada --> Pagada: F8 (Facturar)
    Guardada --> Pendiente: F9 (Crédito + autorización)
    Guardada --> Anulada: Anular (solo admin)
    
    Pendiente --> Pagada: F8 (Cobrar)
    Pendiente --> Devuelta: Devolver (solo admin)
    
    Pagada --> Devuelta: Devolver (solo admin)
    
    Anulada --> [*]
    Devuelta --> [*]
```

**Estados terminales:** Devuelta, Anulada