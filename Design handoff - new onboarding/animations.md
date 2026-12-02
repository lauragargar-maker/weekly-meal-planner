# Animaciones y microinteracciones

Principio: movimiento **corto y con un punto de rebote**, nunca lento ni difuso.
Todo lo que se mueve es `transform` u `opacity` (nunca `width`/`height`/`top`).

## Tokens de movimiento
| Token | Duración | Easing | Uso |
|---|---|---|---|
| color | 120 ms | `ease-out` | fondo/texto en hover |
| transform | 180 ms | `ease-out` | elevación de tarjeta, `scale` de botón |
| sheet | 240 ms | `cubic-bezier(0.22,1,0.36,1)` | entrada/salida de bottom sheet |
| pop | 320 ms | `cubic-bezier(0.34,1.56,0.64,1)` | badge, modal, confirmación |

## Por interacción
| Interacción | Animación |
|---|---|
| Botón — hover | `background-color` 120 ms |
| Botón — pressed | `scale(0.98)` 120 ms; al soltar vuelve con easing `pop` |
| Tarjeta de día (escritorio) — hover | `translateY(-2px)` + aparición de `shadow-pop`, 180 ms |
| Chip — selección | fondo 120 ms + `scale(1.04)` → `1` en 180 ms `pop` |
| Entrar en modo edición | banner `translateY(-8px)` + `opacity 0→1` 240 ms; tarjetas cambian a borde discontinuo con `border-color` 180 ms; escalonado de 20 ms por tarjeta (máx. 7) |
| Salir de modo edición | inverso, 180 ms, sin escalonado |
| Bottom sheet — abrir | panel `translateY(100%)→0` 240 ms `sheet`; scrim `opacity 0→1` 180 ms |
| Bottom sheet — cerrar | `translateY(0→100%)` 200 ms `ease-in`; scrim 150 ms |
| Modal de confirmación — abrir | `scale(0.92)→1` + `opacity`, 320 ms `pop`; scrim 180 ms |
| Cambio de plato confirmado | la fila hace flash de fondo a `verde-50` 240 ms y vuelve; el texto entra con `opacity 0→1` 180 ms |
| Badge "HOY" | `scale(0.8)→1` + `rotate(0→4deg)`, 320 ms `pop`, solo en el primer render |
| Toast | entra `translateY(12px)+opacity` 240 ms `pop`, visible 2200 ms, sale 180 ms |
| Navegación de semana | contenido `opacity 1→0→1` (90 ms + 150 ms) con `translateX(±12px)` según dirección |
| Spinner de carga | `animate-spin` 900 ms lineal |
| Skeleton | `animate-pulse` 1400 ms |
| Barra de progreso de onboarding | `background-color` 240 ms `ease-out` al avanzar de paso |
| Stepper − / + | número con `scale(1.15)→1` 180 ms `pop` |
| Checkbox de regla | fondo 120 ms + ✓ con `scale(0)→1` 180 ms `pop` |

## Reduced motion
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```
Excepción: el spinner se sustituye por un pulso de opacidad de 1.2 s para que se siga
percibiendo la espera. Sheets y modales aparecen sin desplazamiento (solo `opacity`).

## Lo que NO se anima
- El layout de la rejilla de días (nada de FLIP al cambiar de semana).
- Nada de reveal on scroll.
- El logotipo: la rotación es estática.
