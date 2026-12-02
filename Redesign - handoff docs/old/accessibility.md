# Accesibilidad

## Contraste (WCAG AA)
| Combinación | Ratio | Veredicto |
|---|---|---|
| `tinta-900` #26211c sobre `crema-100` #fff8ec | ≈ 14.9:1 | AAA |
| `tinta-500` #6f675b sobre `crema-100` | ≈ 5.6:1 | AA texto normal |
| `tinta-300` #a1988b sobre `crema-100` | ≈ 2.7:1 | **solo decorativo o texto ≥ 19 px 700**. Para metadatos legibles usar `tinta-500`. |
| blanco sobre `verde-500` #2e9e6b | ≈ 3.1:1 | **solo texto grande (≥ 18.66 px 700 / ≥ 24 px)**. Los CTA cumplen porque su texto es 16–17 px **800**; para texto pequeño sobre verde usar `tinta-900`. |
| `verde-100` sobre `verde-500` | ≈ 3.3:1 | idem (mínimo 15 px 700) |
| `verde-700` #20714c sobre `verde-100` #d8f0e2 | ≈ 5.4:1 | AA |
| `tinta-900` sobre `amarillo-500` #f5b52e | ≈ 8.9:1 | AAA — **sobre amarillo el texto siempre es tinta, nunca blanco** |
| `amarillo-700` #8a6512 sobre `amarillo-500` | ≈ 3.0:1 | solo etiquetas ≥ 13 px 800 |
| blanco sobre `rojo-500` #e2432c | ≈ 4.3:1 | AA texto normal |
| `rojo-500` sobre `crema-100` | ≈ 4.0:1 | solo ≥ 18.66 px 700; para errores pequeños usar `rojo-600` #c2371f (≈ 5.4:1) |
| `crema-400` #c9c0ae sobre blanco | ≈ 2.1:1 | solo bordes y estados deshabilitados |

**Reglas derivadas**
- Mensajes de error pequeños: `rojo-600`, no `rojo-500`.
- Nunca texto blanco sobre `amarillo-500`.
- Sobre `verde-500` (LoginScreen) el texto de apoyo va en `verde-100` a 15 px 700 mínimo.
- El estado nunca se comunica **solo** por color: el día de hoy lleva badge "HOY";
  los requisitos cumplidos llevan ✓; los chips activos cambian de fondo y de color de texto.

## Focus rings
Se mantiene el patrón actual del repo: `focus:outline-none focus:ring-2 focus:ring-offset-2`.
- Color por defecto: `ring-verde-500`.
- Sobre fondo `verde-500`: `ring-white` con `ring-offset-verde-500`.
- Sobre fondo `tinta-900` (banner de edición): `ring-amarillo-500` con `ring-offset-tinta-900`.
- Dentro de sheets y modales: `ring-2` **sin** offset.
- Usar `focus-visible` donde se pueda, pero **nunca eliminar** el foco visible.
- `ring-offset-crema-100` sobre el fondo de página, `ring-offset-white` dentro de tarjetas.

## Tamaños de toque
- Mínimo **44×44 px** para todo lo interactivo (WCAG 2.5.8).
- Botones principales: `min-h-[48px]`.
- Chips: alto visual 40 px + `py-1` en el contenedor → área efectiva 48 px.
- Flechas de navegación de semana: 36 px visuales en móvil → añadir `p-1` (área 44 px);
  en escritorio son 44 px reales.
- Steppers − / + de las reglas: 32 px visuales, `p-1.5` → 44 px.
- Filas de plato en modo edición: `min-h-[44px]`, toda la fila es el target.
- Separación mínima entre targets adyacentes: 8 px.

## Jerarquía de encabezados
| Pantalla | h1 | h2 | h3 |
|---|---|---|---|
| LoginScreen | "¡Ñam!" (el logotipo ES el h1) | — | — |
| OnboardingScreen | pregunta del paso | — | — |
| MenuAgendaView | nombre de la casa (visualmente el logotipo) | rango de la semana | nombre de cada día |
| Catálogo | "Nuestros platos" | — | — |
| AddDishModal | — | título del modal (foco al abrir) | — |

- Un solo `h1` por pantalla, sin saltos de nivel.
- "COMIDA"/"CENA" **no** son encabezados: hoy son `<h4>`; pasan a `<p>`/`<span>`
  con `aria-hidden` y el contexto en el `aria-label` del bloque.

## Estados accesibles
- **Cargando**: `role="status" aria-live="polite"`; el texto describe la espera.
- **Error**: `role="alert"`. Mantener el texto de `translateError`.
- **Vacío**: texto real, no solo ilustración.
- **Deshabilitado**: `disabled` real en el `<button>`, no solo `opacity`.
  Si el CTA está deshabilitado por falta de datos, explicar por qué cerca
  ("Faltan 4 platos para llegar a 20").
- **Chips como radios**: `<div role="radiogroup" aria-label="Tipo de plato">` con
  `<button role="radio" aria-checked>`; navegables con flechas.
- **Modal de confirmación**: `role="alertdialog"`, `aria-labelledby`/`aria-describedby`,
  foco inicial en "Cancelar", trampa de foco, `Escape` cierra, foco devuelto al disparador.
- **Bottom sheet**: `role="dialog" aria-modal="true"`, mismas reglas de foco.
- **Badge "HOY"**: texto real en el flujo, no `::before`.
- **Iconos** ☀ ☾ ✎ ✕: `aria-hidden="true"` + `aria-label` en el control contenedor
  (mantener los que ya existen: "Ir a la semana actual", "Ir a la próxima semana", "Editar {value}").
- **`prefers-reduced-motion`**: ver `animations.md`.
