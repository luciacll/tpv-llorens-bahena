# TPV Llorens & Bahena

App de punto de venta para las heladerías Llorens & Bahena 1 y 2 (Playa de Gandia).

- `index.html` se genera con `python3 build.py` desde el `index.html` de la carpeta superior (no editar a mano).
- `firebase-config.js`: configuración web del proyecto de Firebase (no es secreta).
- `firestore.rules`: reglas de la base de datos (solo usuarios con sesión iniciada).
- `sw.js` + `manifest.webmanifest`: app instalable y uso sin cobertura.
- `vendor/`: SDK de Firebase 13.4.0 (compat), servido desde aquí para funcionar sin conexión.

Datos en Firestore: `config/main` (carta, tiendas, zonas), `open/{tienda}_{mesa}` (comandas abiertas),
`days/{tienda}_{AAAA-MM-DD}` (tickets del día en el mapa `t`).
