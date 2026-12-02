# Spec — MenuAgendaView

Archivo: `src/components/MenuAgendaView.tsx`
Capturas: `menu-agenda-desktop-default.png`, `menu-agenda-desktop-proxima-semana.png`,
`menu-agenda-desktop-edit.png`, `menu-agenda-desktop-states.png`,
`menu-agenda-mobile-default.png`, `menu-agenda-mobile-edit.png`

---

## 1. Layout

### Móvil (<768 px)
- Contenedor: `bg-crema-100`, `px-[22px] pt-4 pb-7`.
- Cabecera: logotipo "¡Ñam!" 28 px `rojo-500` rotado −2° a la izquierda; a la derecha,
  nombre de la casa (13 px, 800, `tinta-500`) y código (11 px, 700, `tinta-300`), alineados a la derecha.
- Navegación de semana: fila `justify-between`, `mt-3.5`.
  Flechas: 36×36, `rounded-xl`, `bg-white`, `border-2 border-crema-300`, glifo ‹ / › 18 px 800.
  Centro: rango de fechas 18 px 800 + badge de semana 12 px 800 `verde-500`.
- Lista de días: `flex flex-col gap-2.5`, `mt-4`. **Un elemento por día, siempre los 7.**
- CTA `✎ Editar la semana`: `.btn-dark w-full`, `mt-4` (solo admin).
  Para miembro: texto centrado 13 px 700 `tinta-300` "Solo el admin puede editar el plan."

### Escritorio (≥1024 px)
- Contenedor `max-w-[1280px] mx-auto`, `px-10 pt-7 pb-11`.
- Cabecera en una fila: logotipo 34 px + "Casa JG · código 6767 6767" (15 px 800 `tinta-300`);
  a la derecha, enlaces "Platos" y "Familia" como `.btn-secondary` compactos y el CTA `.btn-dark`.
- Navegación centrada, `mt-6`, flechas 44×44 `rounded-[14px]`, rango 30 px 800,
  etiqueta "SEMANA ACTUAL" 13 px 800 `verde-500` `tracking-[0.08em]` encima.
- **La rejilla depende de la semana que se está viendo** (`weekOffset`):

  **Semana actual (`weekOffset === 0`) — hoy manda.** `flex gap-5 items-stretch`:
  - Columna izquierda: tarjeta de HOY, `w-[340px] flex-none`, `h-full` (se estira a la altura de la rejilla).
  - Columna derecha: `flex-1 grid grid-cols-3 grid-rows-2 gap-3.5` con los otros **6 días** en orden
    cronológico (no se reordena: el día de hoy simplemente sale de la rejilla).
  - Es el layout de la propuesta 2b (`Home Propuestas.dc.html`), no el split 4+3 del código actual.

  **Próxima semana (`weekOffset === 1`) — ningún día destaca.** Aquí no hay "hoy", así que se usa
  el split que ya existe en el componente, con las 7 tarjetas idénticas:
  - Fila 1: `grid grid-cols-4 gap-5` con `firstRowDays` (4 días).
  - Fila 2: `flex justify-center` → `div w-3/4` → `grid grid-cols-3 gap-5` con `secondRowDays` (3 días).
  - Separación entre filas: `mt-5`. Sin badge, sin borde negro, sin sombra dura, sin atenuación.
  - Ver `menu-agenda-desktop-proxima-semana.png`.

- Tablet (768–1023): `grid grid-cols-2 gap-4` en ambas semanas; en la semana actual la tarjeta de hoy
  ocupa las dos columnas de la primera fila (`col-span-2`).

> `firstRowDays`/`secondRowDays` ya están calculados en el componente: se siguen usando tal cual
> para la próxima semana. Para la semana actual basta con derivar `hoy` y `otros` de `sortedDays`
> en el render, sin tocar la lógica de agrupación.

---

## 2. Tarjeta de día

### Escritorio — tarjeta de HOY (columna izquierda, solo semana actual)
- `w-[340px]`, `bg-white`, `border-[3px] border-tinta-900`, `rounded-[26px]`, `p-6`,
  `shadow-[7px_7px_0_#f0e2c8]`, `h-full`.
- Badge "HOY": **absoluto** sobre el envoltorio `relative` — `-top-[13px] right-3.5`,
  `bg-amarillo-500`, `rounded-full`, `px-4 py-1`, 15 px 800, `rotate-[4deg]`, `shadow-badge`, `z-[2]`.
  Al estar fuera del flujo, el nombre del día arranca a la misma altura que en las demás tarjetas.
- Nombre del día + número: 22 px 800 en `rojo-500` ("Miércoles 22").
- Bloques comida/cena: círculo 44×44 (☀ 20 px / ☾ 18 px), etiqueta 12 px 800 `tinta-300`,
  nombre del plato **21 px 800** `leading-[1.25]`. Separador `h-0.5 bg-amarillo-300 my-4.5`.

### Escritorio — día secundario (rejilla 3×2)
- `bg-white`, `rounded-[20px]`, `border-2 border-crema-300`, `p-4`.
- Nombre + número en una línea: 16 px 800.
- Dos líneas compactas de 14 px 700 Nunito Sans, `gap-1.5`, `leading-[1.3]`:
  ☀ `amarillo-500` + comida (`tinta-900`) / ☾ `verde-500` + cena (`tinta-500`).
- Días ya pasados de la semana en curso: `opacity-[0.55]`.

### Escritorio — tarjeta uniforme (próxima semana)
- `bg-white`, `rounded-card` (22), `border-2 border-crema-300`, `p-5`.
- Nombre del día 20 px 800 display; fecha 14 px 700 `tinta-300` Nunito Sans.
- Bloque comida (`mt-3.5`): círculo 34×34 `bg-amarillo-500` con ☀ 16 px +
  etiqueta "COMIDA" 11 px 800 `tinta-300` `tracking-[0.08em]` + nombre 16 px 800 `leading-[1.25]`.
  Gap 10 px entre círculo y texto.
- Separador: `h-0.5 bg-amarillo-300 rounded my-3`.
- Bloque cena: idéntico con círculo `bg-verde-500` `text-white` y ☾ 15 px.
- Si la comida tiene primero + segundo, se listan como dos líneas dentro del bloque
  (`flex flex-col gap-1`), sin viñetas.

### Escritorio — día de hoy
- `.card-hoy`: `border-[3px] border-tinta-900`, `rounded-hoy` (24), `shadow-pop` (`6px 6px 0 #f0e2c8`).
- Badge "HOY": `bg-amarillo-500`, `rounded-full`, `px-3.5 py-1`, 13 px 800, `-rotate-3`, `mb-2`.

### Escritorio — día pasado
- Misma tarjeta normal con `opacity-[0.62]`.

### Móvil — día de hoy
- Envoltorio `relative mt-1.5`.
- Badge "HOY · Miércoles" absoluto: `-top-3 right-3.5`, `bg-amarillo-500`, `rounded-full`,
  `px-3.5 py-1`, 13 px 800, `rotate-[4deg]`, `shadow-badge`, `z-[2]`.
- Tarjeta `.card-hoy` con `p-[18px]`. Círculos 44×44 (☀ 20 px / ☾ 18 px),
  etiqueta 12 px, nombre de plato 19 px 800.
- Separador `h-0.5 bg-amarillo-300 my-3.5`.

### Móvil — día que no es hoy (fila compacta)
- `bg-white`, `rounded-[18px]`, `border-2 border-crema-300`, `py-3 px-3.5`, `flex gap-3`.
- Chip de fecha: 46 px de ancho, `bg-crema-200`, `rounded-xl`, `py-1.5`, `self-start`,
  con abreviatura del día (12 px 800 `tinta-300`) y número (16 px 800 `tinta-500`).
- Contenido: dos líneas de 14 px 700 Nunito Sans, `leading-[1.3]`, `gap-1`.
  ☀ en `amarillo-500` / ☾ en `verde-500`, gap 8 px con el texto. La cena en `tinta-500`.
- **Día pasado**: `opacity-[0.55]`.

---

## 3. Modo edición (toda la semana)

> ⚠ **Sustituido por `specs/edit-day.md` §1 (encargo 2, ronda 2)**: la edición ya no pasa por un
> modo de semana con lápiz por plato, sino por un lápiz único por tarjeta de día. El resto de esta
> spec (layout, tarjetas, estados, responsive) sigue vigente.

- Banner: `bg-tinta-900`, `text-crema-100`, `rounded-[20px]`, `py-3 px-4.5` (móvil) /
  `py-4 px-6` (escritorio), `flex justify-between items-center`.
  Título "✎ Estás editando" 16/19 px 800; subtítulo 12/14 px 700 `#c9c0ae` Nunito Sans.
  Botón "✓ Hecho": `bg-verde-500 text-white rounded-full px-4 py-2` (móvil) / `px-5.5 py-2.5` (escritorio), 14/15 px 800.
- En escritorio el banner es `sticky top-0 z-10` y gana `shadow-toast` al hacer scroll.
- Tarjetas de día: `.card-edit` (borde 2 px **discontinuo** `crema-300`, `rounded-[18px]` móvil /
  `rounded-card` escritorio).
  Título del día 15/17 px 800; si es hoy, color `rojo-500` y sufijo " · HOY".
- Fila de plato tocable: `flex items-center gap-2`, `rounded-xl`, `px-3 py-2.5`, 14 px 700 Nunito Sans.
  - Comida: `bg-amarillo-100`, glifo ☀ `amarillo-500`.
  - Cena: `bg-verde-50`, glifo ☾ `verde-500`.
  - A la derecha ✎ en `tinta-300`. Altura mínima 44 px.
- **No hay botones "+ comida" / "+ cena".** Los platos se cambian tocándolos.

---

## 4. Estados por elemento

| Elemento | Default | Hover | Focus | Activo | Deshabilitado |
|---|---|---|---|---|---|
| Flecha de semana | `bg-white border-2 crema-300`, glifo `tinta-500` | `bg-crema-100` | `ring-2 verde-500 ring-offset-2` | `scale-[0.96]` | `opacity-40`, glifo `crema-400`, `cursor-not-allowed` (semana actual → ‹ ; sin acceso a próxima → ›) |
| Tarjeta de día (no edición) | según arriba | escritorio: `-translate-y-0.5 shadow-pop` | — | — | — |
| Fila de plato (edición) | fondo comida/cena | `brightness-[0.97]` | `ring-2 verde-500` | `scale-[0.99]` | — |
| CTA "Editar la semana" | `.btn-dark` | `bg-tinta-700` | `ring-2 tinta-900` | `scale-[0.98]` | oculto para miembro |
| "✓ Hecho" | `bg-verde-500` | `bg-verde-600` | `ring-2 verde-500 ring-offset-2` | `scale-[0.98]` | — |

### Vacío
Sin menú para la semana: tarjeta centrada `.card`, círculo 64 px `bg-crema-200` con 🍽 30 px,
título 18 px 800 "Aún no hay plan para esta semana", texto 14 px 700 `tinta-500`
"Necesitáis al menos 20 platos en el catálogo.", CTA `.btn-primary` "Añadir platos".

### Cargando
Anillo 56 px `border-4 border-crema-300 border-t-verde-500 animate-spin`,
título 18 px 800 "Montando vuestra semana…", apoyo 14 px 700 `tinta-500`.
Contenedor `role="status" aria-live="polite"`.

### Error
`.card` con `border-[3px] border-rojo-500`, círculo 64 px `bg-rojo-100` con "!" 30 px,
título 18 px 800 `rojo-500`, texto de apoyo 14 px 700 `tinta-500`, CTA `.btn-dark` "Reintentar".
`role="alert"`.

Ver `menu-agenda-desktop-states.png` con los tres estados en la misma imagen.

---

## 5. Responsive — resumen

| | Móvil | Tablet (md) | Escritorio (lg) |
|---|---|---|---|
| Días (semana actual) | lista vertical, hoy destacado, resto compacto | `grid-cols-2`, hoy a `col-span-2` | hoy 340 px a la izquierda + 3×2 |
| Días (próxima semana) | lista vertical uniforme | `grid-cols-2` uniforme | 4 + 3 centrados, sin destacado |
| Padding lateral | 22 px | 32 px | 40 px |
| Gap entre días | 10 px | 16 px | 20 px |
| Círculo de comida/cena | 44 px | 38 px | 34 px |
| Nombre de plato | 19 px (hoy) / 14 px (resto) | 16 px | 16 px |
| CTA de edición | ancho completo, al final | ancho completo | en la cabecera, a la derecha |
