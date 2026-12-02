# Spec — Catálogo de platos

Vista contenida en `src/App.tsx`.
Captura: `catalog-desktop-default.png`

## Layout
- Fondo `crema-100`. Móvil `px-[22px] pt-3.5 pb-6`; escritorio `max-w-[1280px] px-10 pt-7 pb-10`.
- Cabecera: título "Nuestros platos" 24 px (escritorio 30) 800;
  subtítulo "{n} platos en el catálogo de {casa}" 13/15 px 700 `tinta-300` Nunito Sans.
  Acción a la derecha: móvil botón circular 38 px `bg-verde-500 text-white` con "+" 22 px;
  escritorio `.btn-primary` "+ Añadir plato".
- Buscador: píldora `bg-white border-2 border-crema-300 px-4.5 py-2.5`, 15 px 700 Nunito Sans.
  Móvil ancho completo, `mt-3`; escritorio `max-w-[420px]` en la misma fila que los filtros.
- Filtros: chips `gap-2 flex-wrap` — Todos / Primeros / Segundos / Únicos (+ Comida / Cena si aplica).
- Lista: móvil `flex flex-col gap-2`; escritorio `grid grid-cols-3 gap-3`.
  Fila: `bg-white border-2 border-crema-300 rounded-2xl px-4 py-3.5`,
  `flex justify-between items-center`, alto mínimo 56 px.
  Nombre 15/16 px 800; meta "Tipo · Momento · Frecuencia" 12/13 px 700 `tinta-300` Nunito Sans;
  a la derecha ✎ `tinta-300` (solo admin).

## Rol miembro
- Sin "+" ni ✎.
- Aviso: `bg-verde-100 rounded-[18px] px-4 py-3`, 13 px 700 `verde-700` Nunito Sans,
  "💡 ¿Echas algo de menos? Sugiere un plato y le llegará al admin."
- Botón "＋ Sugerir un plato": `border-2 border-dashed border-verde-500 text-verde-500 rounded-full py-3`, 15 px 800.

## Estados
| Estado | Tratamiento |
|---|---|
| Hover fila | `bg-crema-100`; escritorio `-translate-y-0.5` |
| Focus | `ring-2 ring-verde-500 ring-offset-2` |
| Vacío (sin platos) | círculo 64 px `bg-crema-200` + "Vuestro catálogo está vacío" 18 px 800 + `.btn-primary` "Añadir el primer plato" |
| Vacío (búsqueda) | 14 px 700 `tinta-300` "Ningún plato coincide con «{q}»" + enlace "Quitar filtros" |
| Cargando | 6 filas skeleton: `bg-white border-2 border-crema-300 rounded-2xl h-14` con barra interna `bg-crema-200 animate-pulse` |
| Error | `.card border-[3px] border-rojo-500` + "Reintentar" (`.btn-dark`) |
