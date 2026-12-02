# Spec — Editar tocando el día (encargo 2)

Archivos: `src/components/MenuAgendaView.tsx` + `src/components/DishEditor.tsx`
Capturas: `edit-day-mobile-01-semana.png`, `-02-hoja-dia.png`, `-03-anadir-primero.png`,
`-04-elegir-plato.png`, `-05-hoja-dos-pasos.png`, `edit-day-desktop-panel.png`
Referencia viva: `Home Propuestas.dc.html` — turno 4 (`4a`–`4d`, contenido de las pantallas),
turno 5 (`5a`, contenedor en móvil) y turno 6 (`6b`, contenedor en escritorio).
Iconos: `assets/icon-editar.svg`, `icon-comida-sol.svg`, `icon-cena-luna.svg`,
`icon-buscar.svg`, `icon-cerrar.svg`, `icon-chevron-der.svg`, `icon-mas.svg`

Aprobado tal cual. Sustituye a lo que decían `specs/menu-agenda-view.md` §edición y
`specs/dish-editor.md` sobre el lápiz por plato y sobre "cambiar el día entero":
**esas dos partes quedan obsoletas**, el resto de ambas specs sigue vigente.

Las cuatro decisiones de fondo:

1. **Una sola afordancia de edición, igual en todos los días.** Un lápiz por *día*, nunca por comida.
2. **Nada se regenera solo.** No existe "cambiar el día entero": el usuario elige plato a plato.
3. **El formato es por día.** Añadir o quitar el primer plato afecta sólo a ese día y no toca las
   reglas de la casa.
4. **Nunca dos capas abiertas a la vez.** Móvil y escritorio usan contenedores distintos para
   evitarlo (`§0`): una hoja de dos pasos en móvil, un panel lateral no modal en escritorio.

---

## §0 Contenedor — distinto en móvil y en escritorio

El contenido de las pantallas (`§1`–`§4`) es el mismo en los dos tamaños; **lo que cambia es dónde
vive**. Se descartó apilar la hoja del día y la de selección: dos scrims, dos asas y dos ✕ a la vez.

| | Móvil (<1024 px) | Escritorio (≥1024 px) |
|---|---|---|
| Contenedor | **Una sola hoja baja con dos pasos** (`5a`) | **Panel lateral fijo, sin scrim** (`6b`) |
| Paso 1 | Hoja del día (`§2`) | Cabecera del panel + platos del día |
| Paso 2 | La selección (`§4`) **entra deslizando desde la derecha dentro de la misma hoja** | La selección **sustituye el cuerpo del panel**, misma anchura |
| Volver | ‹ en la cabecera (vuelve al paso 1); ✕ cierra todo | ‹ en la cabecera del panel; "✓ Listo" cierra el panel |
| Modalidad | Modal, un solo scrim `tinta-900/50` | **No modal**: la semana sigue operativa a la izquierda |

### Móvil — hoja de dos pasos (`5a`)

- Una única hoja: un scrim, una asa, un ✕. La altura **no cambia** entre pasos (se fija con la del
  paso más alto para que no salte); si el paso 2 no llena, se rellena con la lista.
- Transición: `transform: translateX` 260 ms `ease-out`, paso 1 sale a −24 px con `opacity .6`
  (ver `animations.md`). Con `prefers-reduced-motion`, corte seco.
- Cabecera del paso 2: ‹ circular 44 px a la izquierda (vuelve al día) + título + ✕ a la derecha
  (cierra todo). **Ambos visibles**, nunca sólo uno.
- Al elegir un plato, vuelve automáticamente al paso 1 con el plato ya cambiado. Arrastrar la hoja
  hacia abajo en el paso 2 cierra todo (no vuelve al paso 1).
- Indicador de posición al pie: dos puntos de 8 px (`crema-300` / `tinta-900`) + "Paso 2 de 2".

### Escritorio — panel lateral (`6b`)

- Al abrir un día, la vista de semana pasa a **rejilla de 2 columnas con las 7 tarjetas iguales**
  (se retira temporalmente la tarjeta grande de hoy y la rejilla 3×2) y el panel ocupa
  `w-[430px]` a la derecha, `border-[3px] tinta-900`, `rounded-[24px]`, `shadow-pop` 7 px.
- **Sin scrim y sin foco atrapado.** El día abierto se marca con la etiqueta `EDITANDO`
  (`bg-tinta-900`, texto `crema-100`, píldora 11 px) y borde 3 px; los demás días siguen siendo
  clicables y **cambian el contenido del panel sin cerrarlo**.
- Cabecera del panel: `bg-tinta-900`, día 19 px 800 + subtítulo 12 px `#cfc6b4`, y a la derecha
  **"✓ Listo"** (píldora verde de 40 px) que cierra el panel y devuelve la rejilla normal.
- La selección de plato (`§4`) se pinta **dentro del panel**, no en un popover: mismo ancho,
  cabecera con ‹ que vuelve a la lista del día.
- El panel es `position: sticky; top: 24px` para que acompañe al scroll de la semana.
- Entre 768 y 1023 px (tablet) se usa el contenedor de móvil.

## §1 Semana — el lápiz vive en la tarjeta del día (`4a`)

- **Un único lápiz por tarjeta de día**: círculo de 44 px, `bg-crema-100`, borde 2 px,
  `rounded-full`, glifo ✎ 17–19 px 800 `tinta-900`.
- **Posición: centrado verticalmente en el lado derecho de la tarjeta**, con la lista de comidas
  a su izquierda (`flex; align-items:center; gap:14px`) — idéntico en la tarjeta de hoy y en las
  filas compactas del resto de días. En hoy el lápiz añade borde 2 px `tinta-900` y sombra dura de
  3 px; en el resto, borde 2 px `crema-300`.
- **Comida y cena ya NO tienen lápiz propio.** Se elimina el ✎ por fila que había en hoy.
- **Toda la tarjeta es tocable** y abre la misma hoja del día (`§2`). El lápiz es la señal visual,
  no el único blanco: `<button>` que envuelve la tarjeta,
  `aria-label="Editar el menú del viernes 24"`; el ✎ es decorativo (`aria-hidden`).
- **Pulsado**: borde 3 px `tinta-900` + `scale(0.98)`, 120 ms (ver `animations.md`).
- Miembro (no-admin): sin lápiz y sin tarjeta tocable; sigue el aviso
  "Solo el admin puede editar el plan."

## §2 Contenido del día (`4b`)

Es el paso 1 de la hoja en móvil y el cuerpo del panel en escritorio (`§0`).

- Cabecera: asa de 44×5 px, título del día 22 px 800, subtítulo
  "Toca el plato que quieras cambiar." 13 px `tinta-500`, ✕ circular de 44 px a la derecha.
- Dos bloques, **Comida** y **Cena**, en este orden. Cabecera de bloque:
  `☀ COMIDA · UN PLATO` / `· DOS PLATOS`, 12 px 800 mayúsculas `tinta-300`.
- Filas de plato: alto mínimo 56 px, `rounded-[16px]`, borde 2 px; comida en tono ámbar
  (`bg-#fff4e0` / borde `crema-300`), cena en tono verde (`bg-#e9f6ef` / borde `verde-100`).
  Cada fila: nombre 16–17 px 800 + rol ("Plato principal" / "Primero" / "Segundo") 12,5 px 700, y
  a la derecha "Cambiar ›" 15 px 800. Toda la fila es el target → abre `§4`.
- **Sin "↻ Cambiar el día entero"**: se retira el botón. No hay regeneración de día ni de semana
  desde aquí.
- Nota al pie, `border-dashed` 2 px: "Añadir o quitar el primero cambia **sólo este día**.
  Tus reglas de la casa siguen igual."
- Cerrar: en móvil ✕, arrastrar hacia abajo o tocar el scrim; en escritorio "✓ Listo", Esc o abrir
  otro día. Los cambios se guardan al elegir cada plato (no hay botón "Guardar").
- En escritorio la cabecera de la hoja (asa + título + ✕) la sustituye la cabecera oscura del panel.

## §3 Formato del día — un solo control por comida (`4b`, `4c`)

En la **cabecera de cada bloque**, alineado a la derecha, una píldora de 36 px de alto y 13 px 800:

| Estado del día | Control | Efecto |
|---|---|---|
| Ese bloque tiene 1 plato | `＋ Primer plato` — `bg-crema-100`, borde 2 px `tinta-900` | Abre `§4` para elegir el primero |
| Ese bloque tiene 2 platos | `− Quitar el primero` — `bg-white`, borde 2 px `crema-300` | Retira el plato de arriba, en el acto, sin confirmar |

- Sólo aparece **uno de los dos**, nunca ambos.
- **Afecta a ese día y a esa comida.** No modifica las reglas de la casa ni los demás días, y no
  se propaga a semanas siguientes.
- Quitar es reversible con `＋ Primer plato`; sin toast de deshacer.

### Añadir no crea estados vacíos (`4c`)

1. El usuario toca `＋ Primer plato` en la comida.
2. **Se pasa directamente a la selección** (`§4`) titulada "Comida · primero", con el subtítulo
   "Viernes 24 · elige un plato para empezar" — paso 2 de la hoja en móvil, cuerpo del panel en
   escritorio. No se pinta ningún hueco "Elige el primero".
3. Al elegir, se vuelve al día con los dos platos ya colocados (el nuevo arriba, como "Primero";
   el que había pasa a "Segundo").

- **Si cierra la selección sin elegir, no se añade nada**: el día se queda con un solo plato, tal
  como estaba. No existen huecos vacíos ni el aviso "Falta el primero" en la vista de semana.
- Implica: el cambio de formato **no se persiste hasta que hay plato elegido** — un solo commit.

## §4 Elegir plato (`4d`)

Paso 2 de la hoja en móvil, cuerpo del panel en escritorio (`§0`) — nunca una capa nueva encima.
Misma anatomía que la de `dish-editor.md`, con dos cambios:

- Cabecera: ‹ circular de 44 px + título "Cena · primero" 20 px 800 + subtítulo
  "Viernes 24 · ahora: Crema de calabacín" 12,5 px 700 `tinta-500`.
- Buscador píldora "Buscar un plato…".
- **Filtros: sólo la lista de ingredientes**, en este orden fijo y sin cifras —
  **Todos · Verdura · Carne · Pescado · Pasta · Arroz · Legumbre**. Mismo tamaño que en Platos
  (13 px 800, `px-14 py-6`, borde 2 px), envolviendo en dos filas. "Todos" activo al abrir
  (`bg-tinta-900` / texto `crema-100`).
- **Se elimina el filtro "Va bien aquí"** y cualquier orden "recomendado": la lista es el catálogo
  filtrado, sin ranking oculto.
- Filas de 52 px mínimo: nombre 16 px 800 + ingrediente 12 px 700, y ＋ verde a la derecha.
- **Las reglas de la casa no bloquean ni piden confirmación.** Cuando un plato contradice una regla,
  se dice en su línea de etiqueta, en ámbar `#8a6512`:
  "Pasta · tu regla: nada de pasta por la noche". Sigue siendo seleccionable de un toque.
- Al pie, "Añadir un plato nuevo" en verde 14 px 800 (abre `AddDishModal`).
- Elegir devuelve al contenido del día (`§2`) en el mismo contenedor. Cancelar (‹) también.

## §5 Accesibilidad

- Lápiz y filas: target real ≥44 px; el `<button>` de la tarjeta del día abarca toda la tarjeta.
- Foco `focus:ring-2` verde en tarjetas de día, filas de plato, controles de formato y chips.
- **Móvil**: la hoja es un único `role="dialog" aria-modal="true"` con foco atrapado; el cambio de
  paso mueve el foco al título del paso nuevo y lo anuncia (`aria-live="polite"`). Al cerrar, el
  foco vuelve a la tarjeta del día.
- **Escritorio**: el panel es `<aside role="region" aria-label="Editar el viernes 24">`,
  **sin `aria-modal` y sin foco atrapado** (la semana sigue siendo navegable con Tab). Esc cierra;
  el foco vuelve a la tarjeta del día. Al cambiar de día desde otra tarjeta, se anuncia el día nuevo.
- Los controles de formato anuncian el resultado, no el icono:
  `aria-label="Añadir un primer plato a la comida del viernes 24"`.
- La nota de regla en `4d` va en el `aria-describedby` de la fila, para que no se pierda al no ver
  el color.

## Cambios respecto a lo que hay hoy

| Antes | Después |
|---|---|
| Lápiz por comida en hoy, botón de día en el resto | Un lápiz de 44 px centrado a la derecha de la tarjeta, igual en todos los días |
| Lápiz visible al hacer hover (inservible en táctil) | Lápiz permanente + tarjeta entera tocable |
| "↻ Cambiar el día entero" regeneraba comida y cena | Retirado: el usuario elige plato a plato |
| El número de platos venía sólo de la regla de la casa | Control por día y comida: `＋ Primer plato` / `− Quitar el primero` |
| Añadir dejaba un hueco "Elige el primero" | Añadir abre la selección en el acto; si se cancela, no se añade nada |
| Filtro "Va bien aquí" + reglas que bloqueaban | Sólo filtros de ingrediente; las reglas se avisan en el plato y no bloquean |
| Hoja del día + hoja de plato apiladas (dos scrims, dos ✕) | Móvil: una sola hoja con dos pasos y ‹ para volver |
| En escritorio, el mismo patrón modal que en móvil | Escritorio: panel lateral no modal de 430 px, semana clicable al lado y "✓ Listo" para cerrar |
