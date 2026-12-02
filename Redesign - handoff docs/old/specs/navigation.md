# Spec — Navegación de tres destinos (encargo 3)

Archivos: `src/App.tsx` (cabecera y contenedor de vistas) + nuevo `src/components/BottomNav.tsx`
Captura: `nav-tres-destinos.png`
Referencia viva: `Home Propuestas.dc.html`, turno 3, id `3l`.
Iconos: `assets/icon-nav-semana.svg`, `icon-nav-platos.svg`, `icon-nav-familia.svg`

Aprobado tal cual está diseñado en `3l`. Sin variantes pendientes.

## Los tres destinos

Siempre en este orden, en móvil y en escritorio:

| Orden | Destino | Icono | Ruta / vista |
|---|---|---|---|
| 1 | Semana | calendario con tres puntos | vista por defecto al entrar |
| 2 | Platos | plato visto desde arriba | catálogo |
| 3 | Familia | casa | código, miembros y ajustes |

**El logotipo deja de ser navegación.** "¡Ñam!" es marca; si se toca, no pasa nada
(sin `role="button"`, sin `href`).

---

## §1 Móvil (<768 px) — barra inferior fija

- `position:fixed; bottom:0; left:0; right:0; z-index:10`, `bg-white`, borde superior 2 px
  `tinta-900`, `rounded-t-[20px]`.
- Alto **60 px** + `padding-bottom: env(safe-area-inset-bottom)`.
- Los tres destinos ocupan **1/3 cada uno** (≈130 px de ancho táctil en un móvil de 390 px):
  `flex-1`, columna, icono 22 px sobre etiqueta 12 px 800.
- **Activo**: fondo `amarillo-100` `rounded-[14px]` + icono y texto `rojo-600` (5,1:1).
- **Inactivo**: `tinta-500` (5,4:1). **Nunca `tinta-300`** — no pasa AA.
- El contenido de la página reserva `padding-bottom: 76px + safe-area` para que la barra no tape
  la última tarjeta.
- `<nav aria-label="Principal">` con tres `<a>`/`<button>`; el activo lleva `aria-current="page"`.

## §2 Escritorio (≥768 px) — pestañas en la cabecera

- La barra inferior **se oculta** (`md:hidden`).
- En la cabecera, a la derecha del logotipo: los mismos tres textos 15 px 800, `gap-4`.
- **Activo**: `rojo-600` con subrayado de 3 px `rojo-500` (`border-b-[3px] pb-[3px]`).
  **Inactivo**: `tinta-500`, sin subrayado; al pasar el ratón, subrayado `crema-300`.
- A la derecha del todo: nombre de la casa 13 px 800 `tinta-500` + botón de feedback
  (ver `specs/feedback-button.md` §1).

## §3 Hojas y botón atrás

La app se instala en la pantalla de inicio, así que **no hay botón atrás del navegador**:

- Las hojas (cambiar plato, añadir plato, feedback) se cierran con ✕ o arrastrando hacia abajo.
- La barra inferior está **siempre visible** salvo cuando hay una hoja abierta: entonces queda
  **bajo el scrim** y no es navegable (no se oculta, para que no salte el layout).
- Cambiar de destino **no** conserva el scroll de la vista anterior: cada destino vuelve arriba.
  Excepción: volver de una hoja a la misma vista mantiene la posición.

## Cambios respecto a lo que hay hoy

| Antes | Después |
|---|---|
| Navegación repartida entre el logotipo y enlaces de la cabecera | Tres destinos fijos, mismo orden en los dos tamaños |
| En móvil había que subir a la cabecera para cambiar de sección | Barra inferior fija al alcance del pulgar |
| Estado activo poco marcado | Fondo amarillo (móvil) / subrayado rojo (escritorio), ambos AA |
| El logotipo navegaba | El logotipo es sólo marca |
