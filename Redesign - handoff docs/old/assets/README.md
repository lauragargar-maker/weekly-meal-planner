# Assets

Iconos SVG de 24x24, trazo 2–2.6 px, `fill="none"` y `currentColor`: el color se hereda del
contenedor con `text-*` de Tailwind. Sin librería de iconos nueva.

| Archivo | Dónde se usa |
|---|---|
| `icon-comida-sol.svg` | círculo `amarillo-500` del bloque Comida (MenuAgendaView) |
| `icon-cena-luna.svg` | círculo `verde-500` del bloque Cena (MenuAgendaView) |
| `icon-editar.svg` | fila de plato en modo edición, ✎ del catálogo, editar nombre de casa |
| `icon-mas.svg` | "+ Añadir plato" (catálogo), "+ Añadir un plato nuevo" (sheet) |
| `icon-borrar.svg` | modal de confirmación de borrado |
| `icon-check.svg` | chips activos, CatalogChecklist, "✓ Hecho" |
| `icon-cerrar.svg` | cerrar AddDishModal / sheet |
| `icon-chevron-izq.svg` / `icon-chevron-der.svg` | navegación de semana (MenuAgendaView) |
| `icon-buscar.svg` | buscador del catálogo y del sheet de cambio de plato |

**Uso**: inline en el JSX con `aria-hidden="true"` y el `aria-label` en el botón contenedor.
Tamaño de render: 16–20 px dentro de círculos de 34–44 px; 20 px en botones de navegación.

En los prototipos los iconos aparecen como glifos tipográficos (☀ ☾ ✎ ✕ ⌕) por comodidad
de prototipado; en producción se usan estos SVG.

No hay ilustraciones ni imágenes de producto: el sistema es puramente tipográfico y de color.
Si más adelante se añaden fotos de platos, reservar `rounded-card` y `aspect-[4/3]`.

## Encargos 3 y 4
| Archivo | Uso |
|---|---|
| `icon-feedback.svg` | Botón de feedback en la cabecera (bocadillo con tres puntos), 23 px |
| `icon-nav-semana.svg` | Barra de navegación · Semana (calendario), 22 px |
| `icon-nav-platos.svg` | Barra de navegación · Platos (plato visto desde arriba), 22 px |
| `icon-nav-familia.svg` | Barra de navegación · Familia (casa), 22 px |

Todos con `stroke="currentColor"` y `stroke-width` 2,2 (2,4 el de feedback): heredan el color del
estado activo/inactivo sin duplicar archivos.
