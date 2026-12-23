# Gastos: contexto del proyecto

PWA personal para registrar gastos diarios y llevar listas (supermercado, pendientes) desde un iPhone 13. Los datos se guardan en un Google Sheet del Drive del dueño. Uso individual, en pesos argentinos (ARS). La interfaz y el código están en español rioplatense.

> El repo es **público**. Nunca commitear la URL `/exec` de la Web App ni el token.

## Arquitectura

```
iPhone (PWA instalada desde Safari)
  │  HTML/JS/CSS sin frameworks ni build, servido por GitHub Pages
  │  cola local de cambios pendientes (localStorage)
  ▼  POST text/plain con JSON {token, action, ...}
Google Apps Script (Web App, "Ejecutar como: Yo", acceso "Cualquier usuario")
  ▼
Google Sheet "Gastos", pestañas "Gastos", "Listas" e "Ítems"
```

| Recurso | Dónde |
|---|---|
| Página publicada | https://joserossi.github.io/app-gastos/ |
| Repositorio | https://github.com/joserossi/app-gastos (rama `main`, Pages desde `/`) |
| Sheet | "Gastos" en `Mi unidad/app-backends/app-gastos` |
| Apps Script | Vinculado al Sheet (Extensiones → Apps Script) |
| URL `/exec` y token | Solo en el iPhone (⚙︎ de la app) y en las Propiedades del script. No están en el repo. |

## Archivos

| Archivo | Qué hace |
|---|---|
| `index.html` | Tres vistas (Cargar, Resumen, Listas), barra de pestañas, diálogos de configuración y de opciones de lista |
| `app.js` | Toda la lógica: formulario, formato del monto, cola offline, sincronización, resumen, listas |
| `styles.css` | Tokens de color con modo oscuro (incluye `--cat-1`…`--cat-7`, una por categoría, validadas con la skill dataviz), márgenes seguros del iPhone, inputs de 16px o más (evitan el zoom de iOS) |
| `dev/` | Entorno de desarrollo con datos de ejemplo (ver más abajo) |
| `historial/` | Capturas y registro de cada versión publicada |
| `sw.js` | Service worker: red primero y caché si no hay señal. **Subir `VERSION` en cada cambio.** |
| `manifest.json`, `icons/` | Datos de instalación de la PWA. iOS usa `icon-180.png` como apple-touch-icon. |
| `apps-script/Code.gs` | Backend. Se copia a mano en el editor de Apps Script. |
| `README.md` | Instalación paso a paso para una persona |

## Datos

Columnas del Sheet: `ID | Fecha | Monto | Categoría | Descripción | Creado | Modificado`

- `ID`: UUID generado en el teléfono. Hace que las altas sean idempotentes: si el ID ya existe, se actualiza en vez de duplicar.
- `Fecha`: `yyyy-mm-dd`, elegida por el usuario (se pueden cargar días anteriores, no futuros).
- `Monto`: número con 2 decimales como máximo.
- `Categoría`: una de `Restaurant, Alimentación, Salud, Casa, Familia, Transporte, Ocio`. Está definida en `CATEGORIAS` en **dos lugares**, `app.js` (con su `clave`, que elige el ícono de `ICONOS` y la clase de color `.cat-<clave>`) y `Code.gs` (validación), y se cambian juntas. Una categoría nueva necesita además un ícono y un color en `styles.css`.
- Zona horaria del Sheet: `America/Argentina/Buenos_Aires`, locale `es_AR`.
- Las filas **no** siguen un orden. Al borrar, la última fila pasa al lugar de la borrada.

Listas (pestañas creadas solas por el script al primer uso):
- **Listas:** `ID | Nombre | Orden | Creada`. `Orden` = momento de creación (ms); las listas se muestran por orden.
- **Ítems:** `ID | Lista | Texto | Hecho | Orden | Creado | Modificado`. `Lista` = ID de la lista; `Hecho` = TRUE/FALSE. En la app: pendientes arriba, tachados abajo, cada grupo por `Orden` (creación).
- Borrar en estas pestañas reescribe el bloque de filas sin las borradas (`borrarDonde_`), así que el orden de las filas se conserva.
- En el teléfono: caché `gastos.listas` = `{listas, items}`; las operaciones pendientes se aplican encima con `aplicarOpListas`.

## API (`doPost`)

Pedido: `{"token": "...", "action": "...", ...}` enviado como `Content-Type: text/plain`.

| action | Extra | Respuesta ok | Bloqueo |
|---|---|---|---|
| `ping` | | `{ok:true}` | no |
| `list` | `mes: "yyyy-mm"` | `{ok:true, items:[{id,fecha,monto,categoria,descripcion,creado}]}` | no |
| `add` / `update` | `item: {id,fecha,monto,categoria,descripcion}` | `{ok:true, item}` | sí |
| `delete` | `item: {id}` | `{ok:true}` | sí |
| `listas` | | `{ok:true, listas:[{id,nombre,orden}], items:[{id,lista,texto,hecho,orden}]}` | no |
| `lista.add` / `lista.update` | `item: {id,nombre,orden}` | `{ok:true}` | sí |
| `lista.delete` | `item: {id}` (borra también sus ítems) | `{ok:true}` | sí |
| `lista.limpiar` / `lista.desmarcar` | `item: {id}` (borra los tachados / destacha todo) | `{ok:true}` | sí |
| `item.add` / `item.update` | `item: {id,lista,texto,hecho,orden}` | `{ok:true}` | sí |
| `item.delete` | `item: {id}` | `{ok:true}` | sí |

En la cola del teléfono cada operación lleva `tipo` (`gasto`, `lista` o `item`; las viejas sin `tipo` son gastos) y la acción de la API se arma como `tipo.acción`, salvo para gastos.

Errores: `{ok:false, error, invalido?:true, reintentar?:true}`.
- `"Token inválido"`: la app pide revisar la configuración.
- `invalido:true`: dato rechazado. La app descarta esa operación.
- Cualquier otro error: la app deja la operación pendiente y reintenta cada 30 s.

## Decisiones tomadas y por qué

- **Apps Script como intermediario** en lugar de OAuth y la Sheets API desde el navegador. El login de Google falla en PWAs de iOS en modo standalone, y sin servidor el token de acceso vence cada hora.
- **Acceso "Cualquier usuario"** en la Web App. Con "Solo yo", el pedido desde `github.io` llega sin la sesión de Google, porque Safari no la comparte entre sitios, y Google responde con una página de login. La seguridad la da el token de 40 caracteres guardado en `PropertiesService`. El Sheet sigue siendo privado.
- **POST como `text/plain`**: evita el preflight CORS, que Apps Script no soporta. La respuesta, después de la redirección a `script.googleusercontent.com`, trae `Access-Control-Allow-Origin: *`.
- **Configuración en el teléfono** (localStorage `gastos.config`), así la URL y el token quedan fuera del repo público.
- **Sin `deleteRow()`**: a veces tardaba minutos (se midieron 223 s) y retenía el bloqueo del script, lo que hacía fallar todo lo demás. Borrar = mover la última fila al hueco y vaciar la última.
- **Lecturas sin bloqueo**; escrituras con `tryLock(10000)` que devuelve `reintentar:true` si no lo consigue.
- **Búsqueda por ID con `getValues()`** de la columna A, no con TextFinder.
- **Texto que empieza con `= + - @`** se guarda con `'` adelante para que no se interprete como fórmula (`comoTexto_`).
- **Cola offline**: los cambios se aplican primero en el teléfono y se suben en orden. Una edición o un borrado sobre un alta todavía no subida se combina con ella. La operación que se está enviando no se modifica (`enVuelo`).
- **Monto**: se formatea con puntos de miles mientras se escribe. Un "." tipeado se toma como coma decimal, porque los puntos los pone la app. `parseMonto` acepta `1.234,50`, `1234.5`, `1.500` (= 1500) y `$ 2.300`.
- **Campo del token como texto**, no `password`: el llavero de iOS puede reemplazar lo pegado. La URL y el token se limpian al pegar (espacios, comillas, texto alrededor).
- **Service worker red primero**: los cambios llegan en la primera apertura. Sin señal, usa la caché.

## Cómo publicar cambios

**Frontend:** editar, subir `VERSION` en `sw.js`, commit y `git push`. GitHub Pages publica en 1 o 2 minutos. En el iPhone hay que cerrar la app del todo y abrirla de nuevo.
- En esta PC git necesita `http.sslBackend=schannel`, ya configurado en el repo. Si no, falla con "SSL certificate problem".
- La autenticación es con `gh` (`gh auth setup-git`).

**Backend:** Claude no puede publicar el Apps Script. El dueño tiene que:
1. Pegar el nuevo `Code.gs` en el editor de Apps Script y guardar.
2. Ir a **Implementar → Administrar implementaciones → ✏️ → Versión: Nueva versión → Implementar**. Así la URL no cambia.

No hace falta volver a correr `setup`. Cambiar el nombre del proyecto de Apps Script no afecta nada.

## Historial de versiones (`historial/`)

Cada pase a producción de un cambio visible es una versión nueva (`v1`, `v2`, …). El dueño quiere etiqueta y capturas, no copias navegables.
1. **Antes** de tocar producción, verificar que la versión anterior ya tenga su entrada (la `v1` ya está hecha).
2. Pasar los cambios a producción y publicar.
3. Capturas de la versión nueva: servir la raíz con `python -m http.server 8765` y correr
   `NODE_PATH=<carpeta con playwright-core>/node_modules node historial/capturar.js http://localhost:8765/ historial/vN`.
   Genera solo Cargar y Resumen, en modo claro y oscuro (4 imágenes, a pedido del dueño). Usa datos de ejemplo y bloquea las llamadas a Google. Revisar las imágenes.
4. Agregar la sección `vN` arriba en `historial/CAMBIOS.md` (qué cambió, en lenguaje de usuario, con la tabla de capturas).
5. Commit, `git tag -a vN -m "..."`, `git push --follow-tags` y `gh release create vN --notes "..."`.

## Entorno de desarrollo (`dev/`)

Copia de la app para probar cambios de diseño sin tocar producción ni el Sheet.
- `dev/mock.js` se carga antes que `app.js`: define `window.GASTOS_DEV`, simula el Apps Script con el mismo contrato de la API, carga unos 30 gastos de ejemplo del mes actual y el anterior, y agrega una franja violeta con "Sin conexión" y "Reiniciar".
- Con `GASTOS_DEV`, `app.js` guarda en claves `gastos-dev.*` (no mezcla datos con la app real) y no registra el service worker.
- Se abre con doble clic en `dev/index.html` (file://), o en https://joserossi.github.io/app-gastos/dev/ desde el iPhone.
- **Pasar a producción:** copiar `dev/app.js` y `dev/styles.css` a la raíz; en `index.html` copiar el de `dev/` sacando la línea de `mock.js`, cambiando `../` por `./` en manifest e íconos y volviendo el `<title>` a "Gastos". Subir `VERSION` en `sw.js`. Los estilos `.dev-barra` pueden quedar, porque sin `mock.js` no se usan.

## Cómo probar

- **API con curl:** mandar el JSON desde un **archivo UTF-8** (`--data-binary @archivo.json`). Pasado como argumento en la terminal de Windows, las tildes se rompen y aparece "Categoría inválida" sin que sea un bug. Usar `--ssl-no-revoke` y `-L`.
- **Interfaz:** con `playwright-core` en la carpeta temporal, usando WebKit (el motor de Safari) y `devices['iPhone 13']`, contra `python -m http.server` local o contra la página publicada. WebKit se descarga con `node --use-system-ca node_modules/playwright-core/cli.js install webkit`.
- Usar IDs de prueba con prefijo `prueba-claude-` y **borrarlos al terminar**. El Sheet tiene datos reales.

## Pendientes (ideas acordadas para más adelante)

- **"Registrar gasto" desde una lista:** al terminar una compra, un botón que abra Cargar con Alimentación y el nombre de la lista ya completados. El dueño lo dejó para después (20/11/2026).

## Estado

- 10/11/2026: primera versión en uso. Carga, resumen mensual por categoría, edición, borrado, uso sin conexión, separador de miles y botón × en el monto.
- 20/11/2026: ícono con el $ grande y semitransparente (iOS no admite transparencia real en el ícono: la rellena con negro). Filtro por categoría en el Resumen: tocar una categoría filtra la card Gastos y la × del encabezado lo quita.
- 20/11/2026: **v2 en producción**, rediseño hecho y aprobado en `dev/` (detalle en `historial/CAMBIOS.md`). Producción y `dev/` quedaron iguales salvo `mock.js`, las rutas `../` y el título.
- 20/11/2026: **v3 en producción, con la sección Listas.** Decisiones del dueño: ítems solo de texto; una sola lista continua con pendientes arriba y tachados abajo (sin sección "Comprados"); no se comparte; arranca sin listas. `Code.gs` con listas implementado por el dueño y probado contra el Sheet.
- 22/12/2026: **v4 en producción.** Botón Editar en el índice de Listas (papelera y manija ≡ por lista); ítems pendientes ordenables con su manija, siempre visible (los tachados no se mueven); encabezado 10px más abajo. Sin cambios en `Code.gs`: mover cambia solo `Orden` del elemento movido (punto medio entre vecinos, `reordenar`); si no hay lugar entre dos números, se renumera el grupo. El arrastre usa eventos pointer con `touch-action: none` en la manija, porque el drag & drop del navegador no funciona con el dedo en iOS. Mientras se arrastra (`arrastrando`) no se redibuja.
- Para ver el ícono nuevo hay que eliminar la app y volver a agregarla, porque iOS no actualiza el ícono. Eso borra la configuración y los pendientes del teléfono. Al publicarse la v2, el dueño iba a reinstalar.
