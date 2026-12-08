# Cotizador OTD — instrucciones para Claude Code

## Quién lo usa y cómo hablarle
- Dueño: Carlos Mendoza, asesor de ventas y flotilla en David Wilson Toyota of Las Vegas (3255 E Sahara Ave). No es programador.
- Háblale en **español**, claro y sin tecnicismos. Dile qué cambió y cómo verlo, no cómo funciona el código.
- Él solo dice qué quiere. Tú haces todo: editar, probar, commit y push.

## Qué es
Herramienta propia para hacer hojas de cotización **Out The Door (OTD)** en PDF para su programa de flotilla y su programa de empleados (empresas pequeñas y medianas), mientras no tenga acceso al software oficial del dealer. El PDF **replica el formato oficial de la hoja OTD del dealer**: mismo orden, mismos textos en inglés y mismo estilo. Cualquier cambio al documento debe respetar ese parecido.

- En vivo: https://carlosmndzrua.github.io/cotizador-otd/ (GitHub Pages, rama `main`, raíz del repo). Instalada en su iPhone y en su computadora.
- Sin compilación: todo en `index.html`. PDF con html2pdf.js 0.10.1 (cdnjs). El logo de Toyota of Las Vegas va en base64 en la constante `LOGO`.
- Archivos: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.

## Marca (importante)
Esto es del programa de flotilla y empleados: **no uses la marca "Mendoza Cars" en el documento ni en textos nuevos**, a menos que Carlos lo pida. Su firma es "Carlos Mendoza — Sales and Fleet Consultant" (en español: "Carlos Mendoza — Asesor de ventas y flotilla"). El documento va con la marca del dealer: Toyota of Las Vegas.

## Cómo publicar un cambio (cada vez)
1. Edita `index.html`.
2. **Sube la versión de `CACHE` en `sw.js`** (ahora `cotizador-otd-v10` → `v11`, etc.).
3. Prueba localmente: `python3 -m http.server 8000` y abre `http://localhost:8000`. Revisa que no haya errores en la consola, que la vista previa se vea bien y que los totales cuadren (ver "Matemática").
4. Commit con mensaje corto en español y `git push origin main`. Se publica en ~1 minuto.
5. Dile a Carlos: "Ya está. Cierra el cotizador y ábrelo otra vez."

Cambios normales: publícalos directo. **Pregunta antes** si cambias la fórmula del total, los textos del documento oficial o la forma en que se guardan los datos.

## Datos guardados (NO romper)
- Se guardan en el dispositivo (`store`: `window.storage` → `localStorage` → memoria). No hay servidor.
- Claves: `otd4_draft` (la cotización en curso) y `otd4_defaults` (vendedor, dealer, tasa de impuesto, perfil y cargos predeterminados). Si cambias la forma del estado, el código debe aguantar los datos viejos guardados. No cambies las claves sin migrar.

## Dónde está cada cosa en `index.html`
- `L`: textos fijos del documento en inglés (copiados de la hoja oficial).
- `defaultFees()`: Document Prep Fee $499 (gravable) y License/Title $28.25 (no gravable).
- `defaultState()`: vendedor Carlos Mendoza; dealer Toyota of Las Vegas, (702) 457-2000, 3255 E Sahara Ave · Las Vegas, NV 89104, dwtoyotalasvegas.com; impuesto 8.375 % "Clark County"; vehículo (año, modelo, versión, stock, VIN, cantidad, market/MSRP, precio de venta, descuento, híbrido); trade (allowance, payoff, crédito de impuesto).
- `syncPrice()`: mantiene en línea market, descuento y precio de venta.
- `calc()`: **la matemática**. `solveSaleForOtd()` / `applyTargetOtd()`: calcula el precio de venta a partir de un OTD objetivo.
- `renderDoc()`: arma el documento. `fit()`: escala la vista previa. El botón PDF clona `#doc` y lo pasa a html2pdf (nombre: `OTD_<empresa o stock>_<fecha>.pdf`).
- Funciona con varias unidades (`qty`). El trade solo aplica cuando `qty === 1`.

## Matemática (así cuadra con el dealer)
- Precio por unidad = precio de venta, o market − descuento si no hay precio de venta.
- Crédito de impuesto por trade (Nevada) = mín(allowance, precio), si está activado.
- Base gravable = (precio − crédito) + cargos gravables. Impuesto = base × tasa.
- Total Fees = cargos gravables + cargos no gravables + impuesto (como en la hoja del dealer, Total Fees incluye el impuesto).
- Antes de cargos = precio − allowance + payoff. Due on Delivery = antes de cargos + Total Fees.
- Redondeo a centavos. Si tocas `calc()`, verifica con un ejemplo a mano antes de publicar.

## Estilo
- Controles en español; el documento en inglés, igual que el oficial.
- Debe funcionar bien en iPhone (Safari / app instalada) y en computadora.
- No uses `alert()`, `confirm()` ni `prompt()`: en la app instalada fallan. Ya hay `toast()` para mensajes y confirmación con doble toque.
- Mantén todo en un solo archivo y sin pasos de compilación.
