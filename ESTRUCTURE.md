# Estructura del proyecto

```text
.
├── add-root.js
├── build
│   ├── icon.ico
│   ├── installerHeader.bmp
│   ├── installerIcon.ico
│   ├── installer.nsh
│   ├── installerSidebar.bmp
│   └── uninstallerIcon.ico
├── data
│   ├── alicuotas_iva.js
│   ├── categorias.js
│   ├── categorias_planas.js
│   ├── empresa_default.js
│   ├── ESTRUCTURE.md
│   ├── excel
│   │   ├── Inventario_Ferreteria_Saturno_Completo (1).xlsx
│   │   └── productos.js
│   ├── licencia.lic
│   ├── nuevos.json
│   ├── productos.js
│   ├── PRODUCTOS.md
│   └── vendedor.js
├── database.js
├── docker-compose.yml
├── Dockerfile
├── Dockerfile.electron
├── .dockerignore
├── docs
│   ├── ESTADOS_VENTA.md
│   ├── estructura.md
│   ├── NOTAS.md
│   └── RESET.md
├── .env
├── ESTRUCTURE.md
├── .gitignore
├── init_clean.js
├── licencia.lic
├── middleware
│   ├── auth.js
│   └── license.js
├── package.json
├── package-lock.json
├── public
│   ├── components
│   │   ├── modales.html
│   │   └── navbar.html
│   ├── css
│   │   └── styles.css
│   ├── img
│   │   ├── banco-central-de-venezuela.png
│   │   ├── banco-central-de-venezuela.svg
│   │   ├── bcv-banco-central-de-venezuela-logo-png_seeklogo-17518.png
│   │   ├── bcv-banco-central-de-venezuela-seeklogo.png
│   │   ├── bcv-banco-central-de-venezuela-vector-logo-seeklogo
│   │   │   └── bcv-banco-central-de-venezuela-seeklogo.png
│   │   ├── icon.ico
│   │   └── logo_veloiter.png
│   ├── index.html
│   ├── js
│   │   ├── auth.js
│   │   ├── carrito.js
│   │   ├── categorias.js
│   │   ├── clientes.js
│   │   ├── compras.js
│   │   ├── config.js
│   │   ├── creditos-vencidos.js
│   │   ├── detalle-venta.js
│   │   ├── factura.js
│   │   ├── gastos.js
│   │   ├── inventario.js
│   │   ├── license-guard.js
│   │   ├── license-page.js
│   │   ├── main.js
│   │   ├── notas.js
│   │   ├── paginacion.js
│   │   ├── proveedores.js
│   │   ├── reportes.js
│   │   ├── retenciones.js
│   │   ├── router.js
│   │   ├── sesiones-caja.js
│   │   ├── session.js
│   │   ├── settings-acerca.js
│   │   ├── settings-alicuotas.js
│   │   ├── settings-backup.js
│   │   ├── settings-general.js
│   │   ├── settings-impresora.js
│   │   ├── settings-info.js
│   │   ├── settings-usuarios.js
│   │   ├── tasa.js
│   │   └── ventas.js
│   ├── pages
│   │   ├── categorias.html
│   │   ├── clientes.html
│   │   ├── compras.html
│   │   ├── gastos.html
│   │   ├── inventario.html
│   │   ├── licencia.html
│   │   ├── proveedores.html
│   │   ├── registro-ventas.html
│   │   ├── reportes.html
│   │   ├── settings-acerca.html
│   │   ├── settings-alicuotas.html
│   │   ├── settings-backup.html
│   │   ├── settings-general.html
│   │   ├── settings-impresora.html
│   │   ├── settings-info.html
│   │   ├── settings-usuarios.html
│   │   └── ventas.html
│   └── version.json
├── README.md
├── rotateSecret.sh
├── routes
│   ├── alicuotas.js
│   ├── auth.js
│   ├── cajas.js
│   ├── categorias.js
│   ├── clientes.js
│   ├── compras.js
│   ├── gastos.js
│   ├── impresoras.js
│   ├── inventario.js
│   ├── license.js
│   ├── notas.js
│   ├── productos.js
│   ├── proveedores.js
│   ├── reportes.js
│   ├── reset.js
│   ├── sesiones-caja.js
│   ├── tasa.js
│   ├── usuarios.js
│   ├── v1
│   │   ├── configAuth.js
│   │   └── config.js
│   ├── ventas.js
│   └── versiones.js
├── script
│   ├── crear-tarea-pos.ps1
│   ├── setup-windows.bat
│   └── setup-windows.ps1
├── server.js
├── server_old.js
├── services
│   ├── cashea.service.js
│   ├── compras.service.js
│   ├── config.service.js
│   ├── estados.service.js
│   ├── factura-numero.service.js
│   ├── fiscal.service.js
│   ├── gastos.service.js
│   ├── impresion.service.js
│   ├── impresoras.service.js
│   ├── inventario.service.js
│   ├── license.service.js
│   ├── logger.service.js
│   ├── notas.service.js
│   ├── reportes.service.js
│   ├── reset.service.js
│   ├── usuarios.service.js
│   ├── ventas.service.js
│   └── versiones.service.js
├── sistema_inventario.db
├── src
│   ├── license
│   │   ├── keys.js
│   │   ├── module-map.js
│   │   ├── plans.js
│   │   └── validator.js
│   ├── main copy.js
│   ├── main.js
│   ├── preload.js
│   └── setup.html
├── tests
│   ├── fiscal.test.js
│   └── integracion.test.js
└── tools
    ├── embed-keys.js
    ├── emitidas
    │   ├── 2026-10-13_Prueba_1_full.lic
    │   ├── 2026-10-13_Prueba_1_full.meta.json
    │   ├── 2026-11-13_Inversiones_Ceipo_c_a_full.lic
    │   ├── 2026-11-13_Inversiones_Ceipo_c_a_full.meta.json
    │   ├── 2026-11-13_Inversiones_Ceipo_c_a_standard.lic
    │   ├── 2026-11-13_Inversiones_Ceipo_c_a_standard.meta.json
    │   ├── 2026-11-22_Daniel_Flores_basic.lic
    │   ├── 2026-11-22_Daniel_Flores_basic.meta.json
    │   ├── 2026-11-22_Veloiter_POS_basic.lic
    │   ├── 2026-11-23_INVERSIONES_CEIPO_C_A_basic.lic
    │   ├── 2026-11-23_INVERSIONES_CEIPO_C_A_basic.meta.json
    │   ├── 2026-11-23_INVERSIONES_CEIPO_C_A_full.lic
    │   ├── 2026-11-23_INVERSIONES_CEIPO_C_A_full.meta.json
    │   ├── 2026-12-05_Veloiter_Coorporations_s_a__basic.lic
    │   ├── 2026-12-05_Veloiter_Coorporations_s_a__basic.meta.json
    │   ├── 2027-01-08_Veloiter_POS_standard.lic
    │   ├── 2027-01-08_Veloiter_POS_standard.meta.json
    │   └── historial.json
    ├── generate-keys.js
    ├── generate-license.js
    ├── keys
    │   ├── aes.key
    │   ├── private.pem
    │   └── public.pem
    ├── license-cli.js
    ├── make-token.js
    ├── seller.json
    ├── test-full.lic
    ├── test-standar.lic
    └── test-validator.js

23 directories, 185 files
```
