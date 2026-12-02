# Spec — DishEditor (cambiar un plato)

> ⚠ **Parcialmente sustituida por `specs/edit-day.md` (encargo 2, ronda 2).**
> El disparador ya no es la fila de plato en modo edición, sino el lápiz de la tarjeta del día →
> hoja del día → fila de plato. Se retira "cambiar el día entero" y el filtro "Va bien aquí".
> Lo de aquí sigue valiendo como anatomía del sheet (buscador, filas, estados, comportamiento).

Archivo: `src/components/DishEditor.tsx`

## Disparador
- **Fuera de modo edición**: el nombre del plato es texto plano. No hay lápiz en hover
  (el patrón `opacity-0 group-hover:opacity-100` desaparece: no funciona en táctil).
- **En modo edición**: la fila entera del plato es un `<button>` de ancho completo,
  alto mínimo 44 px, con ✎ `tinta-300` permanente a la derecha.

## Bottom sheet (móvil) / popover (escritorio)
- Scrim `rgba(38,33,28,0.45)`, `z-20`.
- Panel `z-[21]`: `bg-white`, `rounded-t-[28px]`, `px-5.5 pt-4.5 pb-6.5`,
  `max-h-[82%] overflow-y-auto`, `shadow-sheet`.
  En escritorio: popover anclado a la fila, 380 px de ancho, `rounded-sheet`, `shadow-modal`.
- Asa: barra 44×5 `bg-crema-300 rounded` centrada.
- Título 18 px 800 (p. ej. "Comida del miércoles"); subtítulo 13 px 700 `tinta-300`
  con el plato actual.
- Buscador: `bg-crema-100 border-2 border-crema-300 rounded-full px-4.5 py-3`,
  15 px 700 Nunito Sans, placeholder "⌕ Busca un plato…".
- Filtros: chips `gap-2 flex-wrap` (Todos / Primeros / Segundos / Únicos).
- Resultados: filas `bg-crema-100 rounded-[14px] px-3.5 py-3`, `gap-2`,
  nombre 15 px 700, tipo a la derecha 12 px `tinta-300` en mayúsculas.
- Pie: botón "＋ Añadir un plato nuevo" con `border-2 border-dashed border-verde-500`,
  `text-verde-500`, `rounded-full py-3`, 15 px 800, ancho completo.

## Estados
| Estado | Tratamiento |
|---|---|
| Default | lista completa de `compatibleDishes` |
| Hover fila | `bg-crema-200` |
| Focus | `ring-2 ring-verde-500` (dentro del sheet, sin offset) |
| Seleccionado | `bg-verde-50` con ✓ `verde-500` a la derecha |
| Vacío (búsqueda sin resultados) | texto centrado 14 px 700 `tinta-300` "No hay platos que encajen aquí." + botón de añadir |
| Cargando | no aplica (los platos ya están en memoria) |

## Comportamiento (sin cambios de lógica)
- `Escape` cierra; clic en el scrim cierra; foco al buscador al abrir; foco devuelto a la fila al cerrar.
- Elegir un plato llama a `onUpdate(name, category)` exactamente como hoy.
- "Añadir un plato nuevo" abre `AddDishModal` con `slot` y `mealType` actuales.
