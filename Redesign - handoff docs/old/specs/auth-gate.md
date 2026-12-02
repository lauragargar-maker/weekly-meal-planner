# Spec — AuthGate (estados globales)

Archivo: `src/components/AuthGate.tsx`
Captura: `menu-agenda-desktop-states.png` (los tres estados juntos)

**No se toca el árbol de decisión.** Solo cambian los dos bloques visuales que renderiza.

## Cargando
- `min-h-screen bg-crema-100 flex items-center justify-center`, `role="status" aria-live="polite"`.
- Anillo: 56 px, `border-4 border-crema-300 border-t-verde-500 rounded-full animate-spin`
  (sustituye `border-b-2 border-primary-600` de 48 px).
- Texto `mt-4`, 16 px 700 Nunito Sans `tinta-500`: "Cargando…" → **"Montando vuestra semana…"**.
- `prefers-reduced-motion`: sustituir el giro por pulso de opacidad.

## Error de hogar
- `min-h-screen bg-crema-100 flex items-center justify-center p-7`.
- Tarjeta `.card max-w-md` con `border-[3px] border-rojo-500`, `text-center`, `role="alert"`.
- Círculo 64 px `bg-rojo-100` con "!" 30 px 800 `rojo-500`.
- Título `mt-4.5` 20 px 800 `rojo-500`: "No se pudo cargar tu hogar".
- Mensaje (`householdError`) 14 px 700 Nunito Sans `tinta-500`, `mt-2`.
- Acciones `mt-5 flex gap-3 justify-center`: `.btn-primary` "Reintentar" + `.btn-secondary` "Salir".
