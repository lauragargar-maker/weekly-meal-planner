# Spec — LoginScreen

Archivo: `src/components/LoginScreen.tsx`
Capturas: `login-desktop-default.png`, `login-mobile-default.png`

## Layout
- Fondo **a sangre `verde-500` (#2e9e6b)**. Sin tarjeta.
- Móvil: `min-h-screen px-7 pt-14 pb-10`, contenido alineado a la izquierda.
- Escritorio: `flex items-center justify-center`, columna de `max-w-[460px]`, texto a la izquierda.

## Elementos
| Elemento | Móvil | Escritorio | Color |
|---|---|---|---|
| Logotipo "¡Ñam!" | 54 px / 800 / `-rotate-3` | 72 px | `amarillo-500`, `text-shadow: 4px 4px 0 rgba(38,33,28,.22)` (5 px en escritorio) |
| Claim | 19 px / 700 / lh 1.35 | 22 px | `verde-100` |
| Label "TU CORREO" | 13 px / 800 / `tracking-[0.08em]` | igual | `verde-100` |
| Input | píldora blanca, `px-5 py-3.75`, 16 px 700 Nunito Sans | `px-5.5 py-4`, 17 px | texto `tinta-900`, placeholder `tinta-300` |
| CTA | `.btn-dark w-full`, 17 px | 18 px | `tinta-900` / `crema-100` |
| Nota | 14 px 700 centrado | 15 px | `verde-100` |
| Enlace de código de casa | 15 px 800, sobre separador `border-t-2 rgba(255,255,255,.25)`, `pt-4.5 mt-9` | igual | blanco |

Separaciones verticales: claim `mt-3`; label `mt-11`; input `mt-2`; CTA `mt-3`; nota `mt-4`.

## Estados
- **Default**: como arriba.
- **Hover CTA**: `bg-tinta-700`. **Focus**: `ring-2 ring-white ring-offset-2 ring-offset-verde-500`.
- **Input focus**: `ring-2 ring-tinta-900` (sobre fondo verde el ring blanco no contrasta).
- **Cargando** (`sending`): CTA deshabilitado, `opacity-70`, texto "Enviando enlace…",
  anillo de 18 px girando a la izquierda del texto.
- **Error**: párrafo 14 px 800 en `amarillo-500` bajo el input (no rojo: sobre verde no contrasta),
  `role="alert"`.
- **Enviado** (`sent`): sustituye el formulario.
  Círculo 96 px `bg-amarillo-500` con ✉ 44 px y `shadow-pop`; título 26 px 800 "¡Revisa tu correo!";
  texto 16 px 700 `verde-100` con el email en 800 blanco;
  botón secundario píldora blanca con borde `crema-300` "Usar otro email" (14 px 800 `tinta-500`).
- **Vacío**: el CTA queda deshabilitado mientras `email.trim()` esté vacío
  (hoy el guard está en `handleSubmit`; se puede reflejar con `disabled` sin cambiar la lógica).
