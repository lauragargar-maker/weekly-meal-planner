# Spec — AddDishModal

Archivo: `src/components/AddDishModal.tsx`
Capturas: `add-dish-modal-desktop.png`, `add-dish-modal-mobile.png`, `delete-confirm-mobile.png`

## Contenedor
| | Móvil | Escritorio |
|---|---|---|
| Forma | pantalla completa, `fixed inset-0 z-30 bg-white overflow-y-auto` | modal centrado sobre scrim |
| Ancho | 100 % | 560 px |
| Padding | `px-6 pt-6 pb-8` | `py-7 px-8` |
| Fondo | `bg-white` | `bg-crema-100` |
| Radio | 0 | `rounded-sheet` (28) |
| Sombra | — | `0 24px 60px rgba(38,33,28,0.45)` |
| Scrim | — | `rgba(38,33,28,0.5)`, click cierra |

Cabecera: título 20/24 px 800 a la izquierda; botón cerrar circular 34/38 px,
`bg-crema-100` (móvil) / `bg-white` (escritorio), `border-2 border-crema-300`, ✕ 800 `tinta-500`.

## Campos
1. **NOMBRE DEL PLATO** — `.label-nam` + input `border-2 border-tinta-900`, `rounded-2xl`,
   `px-4 py-3`, 16/17 px 700 Nunito Sans, fondo `crema-100` (móvil) / blanco (escritorio).
   Autofoco al abrir.
2. **¿LO GUARDAMOS?** (solo si el nombre es válido y no duplicado) — dos tarjetas seleccionables
   apiladas, `gap-2`: "Solo esta vez" / "Guardarlo en nuestro catálogo".
   Tarjeta: `bg-white border-2 border-crema-300 rounded-2xl px-4 py-3`, 15 px 800;
   seleccionada: `border-verde-500 bg-verde-50` + punto de 18 px `bg-verde-500`.
3. **TIPO DE PLATO** — chips: Primero / Segundo / Plato único (`starter|main|single`).
4. **¿CUÁNDO SE COME?** — chips: Cualquier día / Entre semana / Fin de semana (`anyday|weekday|weekendday`).
5. **MOMENTO DEL DÍA** — chips: Comida / Cena / Ambas (`lunch|dinner|both`).
6. **INGREDIENTE PRINCIPAL (opcional)** — chips en `flex-wrap gap-2`:
   Pasta / Carne / Pescado / Huevo / Legumbre / Verdura (ninguno activo = sin ingrediente).

Chip: `rounded-full border-2 border-crema-300 px-4 py-2`, 14/15 px 800, `text-tinta-500`,
fondo `crema-100` (móvil) / blanco (escritorio); activo `bg-verde-500 border-verde-500 text-white`.
Alto visual 40 px; el contenedor añade `py-1` para llegar a 44 px de target.

Separación entre grupos: `mt-4.5` (móvil) / `mt-5` (escritorio); label→chips `mt-2`.

## Acciones
- CTA principal: `.btn-dark w-full`, `mt-5.5`, "Guardar plato" (o "Guardar cambios" al editar).
- Destructivo (solo al editar un plato existente): texto centrado 15 px 800 `rojo-500`, `mt-3`,
  "Borrar este plato" → abre el modal de confirmación.
- En escritorio no hay botón "Cancelar" separado: cierra el ✕ o el scrim.

## Modal de confirmación de borrado
- Scrim `rgba(38,33,28,0.5)`, `z-[45]`, `p-7`.
- Panel: `bg-crema-100`, `rounded-[26px]`, `py-6.5 px-6`, `max-w-[320px]`, centrado, `shadow-modal`.
- Icono: círculo 60 px `bg-rojo-100` con 🗑 28 px.
- Título 20 px 800 `leading-[1.2]`: ¿Borrar "{nombre}"?
- Texto 14 px 700 Nunito Sans `tinta-500` `leading-[1.4]`:
  "Se quitará del catálogo de la casa. No afecta a las semanas ya planificadas."
- CTA `.btn-danger w-full` "Sí, borrar" (`mt-5`); debajo "Cancelar" 15 px 800 `tinta-500`, `py-3`.
- Sin toast de deshacer (decisión tomada).
- `role="alertdialog"`, foco inicial en "Cancelar", `Escape` cierra.

## Estados
| Estado | Tratamiento |
|---|---|
| Default | nombre vacío, sin grupo "¿lo guardamos?"; CTA deshabilitado |
| Nombre duplicado | borde del input `rojo-500`, mensaje `.error-nam` "Ya existe un plato con este nombre: selecciónalo en la lista", CTA deshabilitado |
| Deshabilitado | `bg-crema-300 text-tinta-400 cursor-not-allowed` (mismo criterio que `canSubmit`) |
| Hover chip | `bg-crema-100` (inactivo) / `bg-verde-600` (activo) |
| Focus | `ring-2 ring-verde-500 ring-offset-2` |
| Guardando | CTA "Guardando…" con anillo de 18 px |
| Error de guardado | `.error-nam` sobre el CTA, `role="alert"` |
