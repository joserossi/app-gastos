# Historial de versiones

Cada versión publicada tiene una etiqueta en git (`v1`, `v2`, …), una página en
[Releases](https://github.com/joserossi/app-gastos/releases) y capturas en `historial/<versión>/`.
Las capturas usan datos de ejemplo, no gastos reales.

Para recuperar el código de una versión: `git checkout v1` (y `git checkout main` para volver).

---

## v4 · desde el 22 de diciembre de 2026

Ordenar y borrar listas.

- Botón Editar en la pantalla de Listas: cada lista muestra una papelera para borrarla y una manija ≡ para moverla.
- Las listas se ordenan arrastrando desde la manija, en el modo Editar.
- Dentro de una lista, los ítems pendientes se ordenan arrastrando desde su manija ≡, siempre visible. Los tachados quedan abajo.
- El orden se guarda en el Sheet y también funciona sin conexión.
- El título de cada pantalla bajó un poco para separarse de la hora y la batería del iPhone.

| | Cargar | Resumen |
|---|---|---|
| Claro | ![](v4/1-cargar-claro.png) | ![](v4/2-resumen-claro.png) |
| Oscuro | ![](v4/1-cargar-oscuro.png) | ![](v4/2-resumen-oscuro.png) |

---

## v3 · 20 de noviembre al 22 de diciembre de 2026

Sección Listas, para el supermercado y otros pendientes.

- Tercera pestaña, Listas: cada lista muestra cuántos pendientes le quedan; se crean desde la misma pantalla.
- Dentro de una lista se cargan ítems uno tras otro sin cerrar el teclado.
- Al tachar un ítem baja al final; al destacharlo vuelve a su lugar.
- Tocando el texto se edita o se borra.
- Menú de cada lista: renombrar, desmarcar todo, borrar tachados y borrar la lista.
- Funciona sin conexión: los cambios se suben solos cuando vuelve la señal.
- Las listas se guardan en las pestañas "Listas" e "Ítems" del mismo Google Sheet.

| | Cargar | Resumen |
|---|---|---|
| Claro | ![](v3/1-cargar-claro.png) | ![](v3/2-resumen-claro.png) |
| Oscuro | ![](v3/1-cargar-oscuro.png) | ![](v3/2-resumen-oscuro.png) |

---

## v2 · 20 de noviembre de 2026

Rediseño de la interfaz.

- Categorías en una grilla de 4 con íconos propios y un color para cada una; las no elegidas se atenúan.
- Fecha con un selector Hoy · Ayer · Otro día y la fecha completa debajo.
- Botón Guardar fijo abajo, siempre visible, que muestra el monto ("Guardar $ 12.500").
- Al editar: borrar, Cancelar y Guardar cambios en la misma barra.
- Resumen con promedio por día y comparación con el mes anterior al mismo día.
- Barras por categoría en el verde de la app, con el ícono de color de cada categoría.
- Lista de gastos más compacta.
- Indicador de estado reducido a un punto de color (verde, ámbar con pendientes, rojo si falta configurar).

| | Cargar | Resumen |
|---|---|---|
| Claro | ![](v2/1-cargar-claro.png) | ![](v2/2-resumen-claro.png) |
| Oscuro | ![](v2/1-cargar-oscuro.png) | ![](v2/2-resumen-oscuro.png) |

---

## v1 · 10 al 20 de noviembre de 2026

Primera versión en uso.

- Carga de gastos con monto, categoría, fecha (hoy, ayer o cualquier día anterior) y descripción opcional.
- Monto con separador de miles mientras se escribe y botón × para borrarlo.
- Siete categorías: Restaurant, Alimentación, Salud, Casa, Familia, Transporte y Ocio, con emojis.
- Resumen del mes: total, barras por categoría con porcentaje y lista de gastos agrupada por día.
- Tocar una categoría del resumen filtra la lista; la × del encabezado quita el filtro.
- Edición y borrado tocando un gasto.
- Uso sin conexión: los gastos quedan pendientes y se suben solos.
- Ícono con el signo $ grande y semitransparente.

| | Cargar | Resumen |
|---|---|---|
| Claro | ![](v1/1-cargar-claro.png) | ![](v1/2-resumen-claro.png) |
| Oscuro | ![](v1/1-cargar-oscuro.png) | ![](v1/2-resumen-oscuro.png) |
