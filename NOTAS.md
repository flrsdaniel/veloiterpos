# Estado del Proyecto

## Funcionalidades implementadas
1. Unidad de venta con soporte para decimales
2. Autorización de créditos por admin (solo cajeros necesitan)
3. Configuración global de crédito en Settings
4. Cálculo dinámico de vencimiento
5. Modal de créditos vencidos + badge en navbar
6. Paginación con filtros funcional

## Configuración actual de crédito
- Trabajar con crédito: ON
- Días de crédito: 7
- Avisar cuando vencen: ON
- Días de aviso anticipado: 2

## Archivos clave
- services/ventas.service.js → lógica de ventas + crédito
- routes/ventas.js → endpoints /credito/*
- public/js/creditos-vencidos.js → modal + badge
- public/js/carrito.js → pendienteFactura() con autorización
- public/js/settings-general.js → config de crédito