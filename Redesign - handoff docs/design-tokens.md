# Design tokens — ¡Ñam!

Sistema **nuevo y completo**. Sustituye al actual; no se fusiona con él.

---

## 1. Color

### Paleta nueva

#### crema — fondos y superficies
| Token | Hex | Uso |
|---|---|---|
| `crema-50` | `#fffdf8` | superficie elevada casi blanca |
| `crema-100` | `#fff8ec` | **fondo de app** (sustituye `bg-gray-50`) |
| `crema-200` | `#f6ecd8` | chip de día, rellenos suaves |
| `crema-300` | `#eadfcd` | **borde por defecto** (2 px) |
| `crema-400` | `#c9c0ae` | borde/texto deshabilitado |
| blanco | `#ffffff` | tarjetas, inputs, nav inferior |

#### tinta — texto y superficies oscuras
| Token | Hex | Uso |
|---|---|---|
| `tinta-900` | `#26211c` | texto principal, borde marcado, botón oscuro |
| `tinta-700` | `#4a4239` | texto secundario fuerte |
| `tinta-500` | `#6f675b` | texto secundario |
| `tinta-400` | `#8a8378` | texto terciario |
| `tinta-300` | `#a1988b` | etiquetas, metadatos, placeholders |

#### verde — color principal (CTA)
| Token | Hex | Uso |
|---|---|---|
| `verde-50` | `#e9f6ef` | fondo de fila "cena" |
| `verde-100` | `#d8f0e2` | avisos suaves, texto sobre verde oscuro |
| `verde-500` | `#2e9e6b` | **primario**: CTA, iconos de cena, activos |
| `verde-600` | `#258057` | hover del primario |
| `verde-700` | `#20714c` | texto sobre `verde-100` |

#### amarillo — destacados
| Token | Hex | Uso |
|---|---|---|
| `amarillo-100` | `#fff4e0` | fondo de fila "comida" |
| `amarillo-300` | `#f0e2c8` | **color de la sombra dura** y separadores |
| `amarillo-500` | `#f5b52e` | badge HOY, círculo del sol, tarjeta de código |
| `amarillo-700` | `#8a6512` | texto sobre amarillo |

#### rojo — acento de marca y destructivo
| Token | Hex | Uso |
|---|---|---|
| `rojo-100` | `#ffdcd5` | fondo del icono de borrado |
| `rojo-500` | `#e2432c` | logotipo, badge ADMIN, paso de onboarding, destructivo |
| `rojo-600` | `#c2371f` | hover destructivo |

> El rojo es **acento**, nunca CTA principal salvo en confirmación de borrado.
> Máximo dos colores de fondo por pantalla (`crema-100` + blanco, o `verde-500` en pantallas de acceso).

### Before → after de color
| Antes (borrar) | Después |
|---|---|
| `primary-50 #f0f9ff` … `primary-900 #0c4a6e` (escala completa) | **eliminar toda la escala `primary`** |
| `bg-primary-600` (CTA) | `bg-verde-500` |
| `hover:bg-primary-700` | `hover:bg-verde-600` |
| `focus:ring-primary-500` | `focus:ring-verde-500` |
| `text-primary-600` / `text-primary-700` | `text-verde-600` / `text-verde-700` |
| `border-primary-500` / `border-primary-600` (borde izq. de comida/cena) | se elimina el borde izquierdo: fila `bg-amarillo-100` (comida) / `bg-verde-50` (cena) |
| `border-primary-300` (select de DishEditor) | `border-tinta-900` |
| `bg-gray-50` (fondo app y tarjeta de día) | `bg-crema-100` (app) / `bg-white` (tarjeta) |
| `text-gray-900` | `text-tinta-900` |
| `text-gray-700` | `text-tinta-500` |
| `text-gray-600` / `text-gray-500` / `text-gray-400` | `text-tinta-500` / `text-tinta-300` / `text-crema-400` |
| `border-gray-200` / `border-gray-300` | `border-crema-300` (siempre 2 px) |
| `bg-gray-200` (btn secundario) | `bg-white border-2 border-crema-300` |
| `hover:bg-gray-50` / `hover:bg-gray-100` | `hover:bg-crema-100` |
| `text-red-600` (errores) | `text-rojo-600` |
| `bg-black/40` (scrim modal) | `bg-[rgba(38,33,28,0.5)]` |

---

## 2. Tipografía

Cargar en `index.html`:

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito+Sans:wght@400;600;700;800&family=Baloo+2:wght@500;600;700;800&display=swap" rel="stylesheet">
```

| Familia | Token Tailwind | Uso | Pesos |
|---|---|---|---|
| **Baloo 2** | `font-display` | titulares, botones, etiquetas, números, toda la UI | 600, 700, **800** |
| **Nunito Sans** | `font-sans` | párrafos, descripciones, metadatos, nombres de plato en listas densas | 400, 700 |

Baloo 2 es la familia por defecto del `body`. Nunito Sans se aplica explícitamente
con `font-sans` en textos de lectura.

### Escala
| Rol | Móvil | Escritorio | Peso | Line-height | Familia |
|---|---|---|---|---|---|
| Logotipo hero | 54 px | 72 px | 800 | 1.0 | display |
| Logotipo en barra | 28 px | 34 px | 800 | 1.0 | display |
| H1 pantalla | 30 px | 34 px | 800 | 1.15 | display |
| H2 sección / semana | 24 px | 30 px | 800 | 1.15 | display |
| H3 día (tarjeta) | 19 px | 20 px | 800 | 1.2 | display |
| Plato destacado | 19 px | 16 px | 800 | 1.25 | display |
| Botón | 16–17 px | 15–18 px | 800 | 1 | display |
| Cuerpo | 15 px | 16 px | 700 | 1.4 | sans |
| Cuerpo denso (lista) | 14 px | 14 px | 700 | 1.3 | sans |
| Etiqueta (mayúsculas) | 12–13 px | 13 px | 800 | 1 | display |
| Metadato | 12 px | 13 px | 700 | 1.3 | sans |
| Micro | 11 px | 11 px | 700 | 1.2 | sans |

- Las etiquetas de sección van en **MAYÚSCULAS** con `letter-spacing: 0.08em`
  (`tracking-[0.08em]`), color `tinta-300`.
- El logotipo "¡Ñam!" siempre lleva `transform: rotate(-2deg)` (barra) o `-3deg` (hero).
- `text-wrap: pretty` en párrafos.

### Before → after de tipografía
| Antes | Después |
|---|---|
| sin `fontFamily` en config (system sans) | `font-display` = Baloo 2, `font-sans` = Nunito Sans |
| `text-2xl font-bold` (H1) | `text-[30px] md:text-[34px] font-extrabold font-display` |
| `text-3xl font-bold` (semana) | `text-2xl md:text-[30px] font-extrabold` |
| `text-lg font-semibold` (Comida/Cena) | etiqueta `text-xs font-extrabold tracking-[0.08em] text-tinta-300` |
| `text-sm font-medium` (labels de form) | `text-[13px] font-extrabold tracking-[0.08em] text-tinta-300 uppercase` |

---

## 3. Espaciado

Escala base de 4 px; en la práctica se usa este subconjunto:

| Token | px | Uso |
|---|---|---|
| `1.5` | 6 | gap de barras de progreso |
| `2` | 8 | gap entre chips, gap interno |
| `2.5` | 10 | gap entre tarjetas de día (móvil) |
| `3` | 12 | padding de fila, gap de iconos |
| `3.5` | 14 | padding de tarjeta compacta |
| `4` | 16 | padding estándar, separación entre bloques |
| `4.5` | 18 | padding de tarjeta destacada |
| `5` | 20 | padding de tarjeta desktop, gap de grid |
| `5.5` | 22 | padding lateral de pantalla (móvil) |
| `7` | 28 | padding lateral de pantallas de acceso |
| `8` | 32 | separación de secciones |
| `10` | 40 | padding lateral desktop |

Padding de pantalla: móvil `px-[22px]` (acceso/onboarding `px-7`), escritorio `px-10`,
contenedor máximo `max-w-[1280px] mx-auto`.

---

## 4. Radios

| Token | Valor | Uso |
|---|---|---|
| `rounded-full` | 999 px | **todos los botones**, chips, badges, avatares |
| `rounded-sheet` | 28 px | bottom sheet (solo esquinas superiores) |
| `rounded-[26px]` | 26 px | modal de confirmación |
| `rounded-hoy` | 24 px | tarjeta del día de hoy |
| `rounded-card` | 22 px | tarjeta estándar, tarjeta de día en escritorio |
| `rounded-[20px]` | 20 px | banner de edición, input grande |
| `rounded-[18px]` | 18 px | tarjeta de día compacta (móvil) |
| `rounded-2xl` (16) | 16 px | input, fila de lista |
| `rounded-xl` (12–14) | 12–14 px | chip de día, fila de plato en edición |

### Before → after
| Antes | Después |
|---|---|
| `rounded-lg` (8 px) en botones | `rounded-full` |
| `rounded-lg` en tarjetas | `rounded-card` (22 px) |
| `rounded-xl` en modal | `rounded-sheet` (28 px) / 26 px en confirmación |
| `rounded` (4 px) en bloque de comida | `rounded-xl` (12 px) |

---

## 5. Sombras y bordes

La firma visual del rediseño es **borde sólido + sombra dura desplazada**, no blur suave.

| Token | Valor | Uso |
|---|---|---|
| `shadow-pop` | `6px 6px 0 #f0e2c8` | tarjeta del día de hoy, tarjeta recomendada |
| `shadow-pop-sm` | `5px 5px 0 #f0e2c8` | input destacado, tarjeta de código |
| `shadow-badge` | `0 4px 0 rgba(38,33,28,0.15)` | badge HOY |
| `shadow-modal` | `0 20px 50px rgba(38,33,28,0.35)` | modal de confirmación |
| `shadow-sheet` | `0 -12px 40px rgba(38,33,28,0.25)` | bottom sheet |
| `shadow-toast` | `0 8px 24px rgba(38,33,28,0.30)` | toast |

Bordes: **2 px** por defecto (`border-2 border-crema-300`); **3 px `border-tinta-900`**
para énfasis (día de hoy, input activo/principal); **2 px dashed `crema-300`** en modo edición.

### Before → after
| Antes | Después |
|---|---|
| `shadow-md` en `.card` | `border-2 border-crema-300` (sin sombra) |
| `shadow-xl` en modal | `shadow-modal` |
| `hover:shadow-md` en tarjeta de día | `hover:-translate-y-0.5 hover:shadow-pop` |
| `border-l-4 border-primary-500` | eliminado (se sustituye por fondo de fila + icono circular) |

---

## 6. Z-index

| Token | Valor | Uso |
|---|---|---|
| `z-0` | 0 | contenido |
| `z-10` | 10 | cabecera sticky, nav inferior |
| `z-20` | 20 | scrim del bottom sheet |
| `z-[21]` | 21 | bottom sheet |
| `z-30` | 30 | editor de plato a pantalla completa (móvil) |
| `z-40` | 40 | toast |
| `z-[45]` | 45 | modal de confirmación de borrado |
| `z-50` | 50 | reservado (no usar) |

---

## 7. Transiciones

| Token | Valor | Uso |
|---|---|---|
| `duration-120` | 120 ms | color de fondo/texto en hover |
| `duration-180` | 180 ms | transform de botones y tarjetas |
| `duration-240` | 240 ms | entrada/salida de bottom sheet |
| `duration-320` | 320 ms | aparición con rebote (badge, modal) |
| `ease-out` | `cubic-bezier(0,0,0.2,1)` | por defecto |
| `ease-pop` | `cubic-bezier(0.34,1.56,0.64,1)` | rebote |
| `ease-sheet` | `cubic-bezier(0.22,1,0.36,1)` | sheet |

Ver `animations.md` para el detalle por interacción.

---

## 8. `tailwind.config.js` — SUSTITUIR

```js
/** @type {import('tailwindcss').Config} */
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {
      colors: {
        crema:    { 50:'#fffdf8', 100:'#fff8ec', 200:'#f6ecd8', 300:'#eadfcd', 400:'#c9c0ae' },
        tinta:    { 300:'#a1988b', 400:'#8a8378', 500:'#6f675b', 700:'#4a4239', 900:'#26211c' },
        verde:    { 50:'#e9f6ef', 100:'#d8f0e2', 500:'#2e9e6b', 600:'#258057', 700:'#20714c' },
        amarillo: { 100:'#fff4e0', 300:'#f0e2c8', 500:'#f5b52e', 700:'#8a6512' },
        rojo:     { 100:'#ffdcd5', 500:'#e2432c', 600:'#c2371f' },
      },
      fontFamily: {
        display: ['"Baloo 2"', 'ui-rounded', 'system-ui', 'sans-serif'],
        sans:    ['"Nunito Sans"', 'system-ui', 'sans-serif'],
      },
      borderRadius: { card: '22px', hoy: '24px', sheet: '28px' },
      boxShadow: {
        pop:      '6px 6px 0 #f0e2c8',
        'pop-sm': '5px 5px 0 #f0e2c8',
        badge:    '0 4px 0 rgba(38,33,28,0.15)',
        modal:    '0 20px 50px rgba(38,33,28,0.35)',
        sheet:    '0 -12px 40px rgba(38,33,28,0.25)',
        toast:    '0 8px 24px rgba(38,33,28,0.30)',
      },
      transitionTimingFunction: {
        pop:   'cubic-bezier(0.34,1.56,0.64,1)',
        sheet: 'cubic-bezier(0.22,1,0.36,1)',
      },
      transitionDuration: { 120:'120ms', 180:'180ms', 240:'240ms', 320:'320ms' },
    },
  },
  plugins: [],
}
```

> **Eliminar** por completo el bloque `colors.primary` anterior.

---

## 9. `src/index.css` — SUSTITUIR

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  body {
    @apply bg-crema-100 text-tinta-900 font-display antialiased;
  }
  p { text-wrap: pretty; }
}

@layer components {
  /* --- botones (todos píldora, peso 800) --- */
  .btn-primary {
    @apply inline-flex items-center justify-center gap-2 bg-verde-500 text-white font-extrabold
           px-6 py-3.5 rounded-full min-h-[48px] transition-colors duration-120
           hover:bg-verde-600 active:scale-[0.98]
           focus:outline-none focus:ring-2 focus:ring-verde-500 focus:ring-offset-2
           disabled:bg-crema-300 disabled:text-tinta-400 disabled:cursor-not-allowed;
  }
  .btn-dark {
    @apply inline-flex items-center justify-center gap-2 bg-tinta-900 text-crema-100 font-extrabold
           px-6 py-3.5 rounded-full min-h-[48px] transition-colors duration-120
           hover:bg-tinta-700 active:scale-[0.98]
           focus:outline-none focus:ring-2 focus:ring-tinta-900 focus:ring-offset-2;
  }
  .btn-secondary {
    @apply inline-flex items-center justify-center gap-2 bg-white text-tinta-500 font-extrabold
           px-6 py-3.5 rounded-full min-h-[48px] border-2 border-crema-300
           transition-colors duration-120 hover:bg-crema-100
           focus:outline-none focus:ring-2 focus:ring-verde-500 focus:ring-offset-2;
  }
  .btn-danger {
    @apply inline-flex items-center justify-center bg-rojo-500 text-white font-extrabold
           px-6 py-3.5 rounded-full min-h-[48px] transition-colors duration-120
           hover:bg-rojo-600 focus:outline-none focus:ring-2 focus:ring-rojo-500 focus:ring-offset-2;
  }

  /* --- superficies --- */
  .card      { @apply bg-white rounded-card border-2 border-crema-300 p-4 md:p-5; }
  .card-hoy  { @apply bg-white rounded-hoy border-[3px] border-tinta-900 p-[18px] shadow-pop; }
  .card-edit { @apply bg-white rounded-[18px] border-2 border-dashed border-crema-300 p-3.5; }

  /* --- chips (filtros, tipo de plato, día de la semana) --- */
  .chip {
    @apply inline-flex items-center rounded-full border-2 border-crema-300 bg-white
           text-tinta-500 font-extrabold text-sm px-4 py-2 min-h-[40px]
           transition-colors duration-120 cursor-pointer hover:bg-crema-100
           focus:outline-none focus:ring-2 focus:ring-verde-500 focus:ring-offset-2;
  }
  .chip-on { @apply bg-verde-500 border-verde-500 text-white hover:bg-verde-600; }

  /* --- formulario --- */
  .input-nam {
    @apply w-full bg-white border-2 border-crema-300 rounded-2xl px-4 py-3
           text-base font-bold font-sans text-tinta-900 placeholder:text-tinta-300
           transition-colors duration-120
           focus:outline-none focus:border-tinta-900 focus:ring-2 focus:ring-verde-500;
  }
  .input-hero { @apply input-nam border-[3px] border-tinta-900 rounded-[20px] text-xl font-extrabold shadow-pop-sm; }
  .label-nam  { @apply block text-[13px] font-extrabold tracking-[0.08em] uppercase text-tinta-300 mb-1.5; }
  .help-nam   { @apply text-[13px] font-bold font-sans text-tinta-300 mt-1.5; }
  .error-nam  { @apply text-sm font-bold text-rojo-600 mt-1.5; }
}
```

### Before → after de clases de componente
| Clase antes | Clase después | Nota |
|---|---|---|
| `.btn-primary` azul, `rounded-lg`, `px-4 py-2` | `.btn-primary` verde, `rounded-full`, `px-6 py-3.5`, alto mín. 48 px | mismo nombre → los usos existentes no cambian |
| `.btn-secondary` `bg-gray-200` | `.btn-secondary` blanco con borde 2 px | mismo nombre |
| `.card` `rounded-lg shadow-md p-6` | `.card` `rounded-card border-2` sin sombra | mismo nombre |
| — | `.btn-dark`, `.btn-danger`, `.card-hoy`, `.card-edit`, `.chip`, `.chip-on`, `.input-nam`, `.input-hero`, `.label-nam`, `.help-nam`, `.error-nam` | nuevas |

Se conservan los tres nombres existentes a propósito: así los componentes que ya los usan
(`OnboardingScreen`, `LoginScreen`, `AuthGate`, `MenuAgendaView`) heredan el rediseño
sin tocar su JSX antes de refinarlos.
