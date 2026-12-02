> **OBSOLETA — julio 2026.** Sustituida por `specs/onboarding-v2.md` (encargo 1: onboarding
> por pasos honestos, código de la beta, reglas condicionales, platos de base).
> Se conserva sólo como referencia del diseño anterior. **No implementar desde aquí.**

# Spec — OnboardingScreen

Archivo: `src/components/OnboardingScreen.tsx`
Captura: `onboarding-mobile-step1.png`

## Layout
- Fondo `crema-100`, `min-h-screen`. Móvil `px-7 pt-6 pb-9`; escritorio centrado, `max-w-lg`.
- Barra de progreso arriba: 3 segmentos `flex-1 h-1.5 rounded-full`, `gap-1.5`.
  Completados/actual `bg-rojo-500`, pendientes `bg-crema-300`.
- Etiqueta "PASO N DE 3": 13 px 800 `rojo-500` `tracking-[0.08em]`, `mt-7`.
- H1: 30 px (escritorio 34) 800, `leading-[1.15]`, `mt-2`.
- Subtítulo: 15 px 700 Nunito Sans `tinta-500`, `mt-2.5`.
- CTA principal al final: `.btn-primary w-full`, `mt-8`.

## Bloques
### Tabs Crear / Unirme
`flex gap-2`, cada uno `.chip flex-1 justify-center` (activo `.chip-on`), alto mín. 44 px.
Mantener `role="tablist"`/`role="tab"`/`aria-selected`.

### Campos
- Label `.label-nam` (mayúsculas, 13 px 800, `tinta-300`).
- Nombre del hogar y código: `.input-hero` — `border-[3px] border-tinta-900`, `rounded-[20px]`,
  `px-5 py-3.75`, 20 px 800, `bg-white`, `shadow-pop-sm`.
- Ayuda: `.help-nam` 13 px 700 `tinta-300`, `mt-1.5`.

### Selector "La semana empieza en…"
Tres chips `flex-1` (Sábado / Domingo / Lunes), `gap-2`, alto 44 px, activo `.chip-on`.
Debajo, ayuda "Podrás cambiarlo más adelante en Familia."

### Tarjeta "Usar los platos de siempre" (recomendada)
`bg-white`, `border-[3px] border-tinta-900`, `rounded-card`, `p-4.5`, `shadow-pop-sm`, `relative`.
Badge "RECOMENDADO": absoluto `-top-3 right-3.5`, `bg-amarillo-500`, `rounded-full`, `px-3 py-0.5`,
12 px 800, `rotate-[4deg]`.
Radio: círculo 22 px con `border-[7px] border-verde-500` cuando está activo;
`border-2 border-crema-400` cuando no.
Título 17 px 800; descripción 14 px 700 Nunito Sans `tinta-500` `leading-[1.4]`.
Chips de ejemplo: `bg-crema-100 border-2 border-crema-300 rounded-full px-3 py-1`, 12 px 800 `tinta-500`.

### Opción "Prefiero elegirlos yo"
Tarjeta `bg-white border-2 border-crema-300 rounded-card p-4`, radio 22 px sin relleno,
título 16 px 800 `tinta-500`, ayuda 13 px 700 `tinta-300`.

### Paso 3 — reglas
Fila por regla: `bg-white border-2 border-crema-300 rounded-2xl py-3 px-3.5 flex items-center gap-3`.
- Casilla 26 px `rounded-lg`; activa `bg-verde-500` con ✓ blanco; inactiva `bg-white border-2 crema-300`.
- Texto 15 px 800 + sufijo 15 px 700 `tinta-500`.
- Stepper: `bg-crema-100 border-2 border-crema-300 rounded-full p-1`, botones circulares 24 px
  `bg-tinta-900 text-crema-100` (− / +), número 16 px 800 (rango 1–7).
  En móvil los botones se agrandan a 32 px para cumplir el target de 44 px con el padding.

### Contador de mínimos (modo manual)
`bg-white border-2 border-crema-300 rounded-full px-4 py-2`, 13 px 800 `tinta-500`, centrado.
**Es informativo, no un botón** — sin `cursor-pointer`, sin `role="button"`.
CTA "Seguir" deshabilitado (`bg-crema-300 text-tinta-400`) hasta llegar a 20.

## Estados
| Estado | Tratamiento |
|---|---|
| Default | como arriba |
| Hover en tarjeta/chip | `bg-crema-100` |
| Focus | `ring-2 ring-verde-500 ring-offset-2` |
| Activo | `scale-[0.99]` |
| Deshabilitado | CTA `bg-crema-300 text-tinta-400 cursor-not-allowed` |
| Cargando (`submitting`) | CTA "Configurando…" con anillo de 18 px, `disabled` |
| Error | `.error-nam` sobre el CTA, `role="alert"` |
| Vacío | no aplica (formulario) |
