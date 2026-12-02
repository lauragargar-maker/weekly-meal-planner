# Handoff visual — ¡Ñam! (rediseño de Weekly Meal Planner)

## Qué es esto
Paquete de handoff para aplicar un **rediseño 100 % visual** sobre el repositorio
`lauragargar-maker/weekly-meal-planner` (rama `main`).

Los archivos de este bundle son **referencias de diseño**: los prototipos están hechos en HTML
para enseñar el aspecto y el comportamiento deseados, **no son código de producción para copiar**.
La tarea es **recrear ese diseño en el codebase real** (React 18 + TypeScript + Vite + Tailwind),
con sus patrones actuales.

**Fidelidad: alta (hi-fi).** Colores, tipografías, espaciados y radios son finales.
Se espera una implementación fiel al píxel dentro de lo razonable en web responsive.

## Ronda 2 — encargo 1: onboarding (agosto 2026)

Esta entrega **añade** un encargo cerrado sobre el bundle anterior; el resto sigue vigente tal cual.

- Spec nueva: **`specs/onboarding-v2.md`** — leerla completa antes de tocar `OnboardingScreen.tsx`.
- `specs/onboarding-screen.md` queda **obsoleta** (marcada en su cabecera). No implementar desde ahí.
- Capturas nuevas: `screenshots/onboarding-v2-mobile-01…08.png`.
- `component-map.md` y `CHANGELOG-visual.md` recogen el antes → después.

Lo que cambia de fondo, en una línea: **el onboarding deja de mentir sobre cuántos pasos hay**.
Bifurcación crear/unirse sin numerar, código de la beta validado antes de los tres pasos, y los tres
pasos son estructura de las comidas → reglas → platos de base. Se retiran el selector de inicio de
semana, los roles y la elección "platos de siempre / elegirlos yo".

Este flujo **no está en `prototipo/`**: la referencia son las capturas y la spec.

## Ronda 2 — encargos 3 y 4: navegación y feedback (agosto 2026)

Dos encargos pequeños y cerrados, ambos sobre la cabecera y el chrome de la app:

- **`specs/navigation.md`** — tres destinos fijos (Semana · Platos · Familia): barra inferior en
  móvil, pestañas en la cabecera en escritorio. El logotipo deja de navegar.
  Nuevo `src/components/BottomNav.tsx`. Captura: `nav-tres-destinos.png`.
- **`specs/feedback-button.md`** — botón circular de 44 px en la cabecera (icono de bocadillo,
  `assets/icon-feedback.svg`) que abre una hoja de feedback corta.
  Nuevo `src/components/FeedbackSheet.tsx`. Capturas: `feedback-mobile-01-boton.png`,
  `feedback-mobile-02-hoja.png`.

El botón flotante de feedback que se barajó antes **no se implementa**: solapaba con la barra
inferior. Tampoco están en `prototipo/`; la referencia son las capturas y las specs.

## Ronda 2 — encargo 2: editar tocando el día (agosto 2026)

- Spec nueva: **`specs/edit-day.md`** — leerla antes de tocar `MenuAgendaView.tsx` / `DishEditor.tsx`.
- De `specs/menu-agenda-view.md` quedan **obsoletas** las partes de edición por comida; de
  `specs/dish-editor.md`, el lápiz al hacer hover y "cambiar el día entero". El resto de ambas sigue vigente.
- Capturas nuevas: `screenshots/edit-day-mobile-01…04.png`.

En una línea: **un solo lápiz por día, nada se regenera solo, y el número de platos se decide día a
día**. Añadir un primero abre directamente la selección de plato; si se cancela, no se añade nada.
El contenedor **no es el mismo en los dos tamaños** (ver `edit-day.md` §0): en móvil, una única hoja
baja con dos pasos; en escritorio, un panel lateral de 430 px **no modal** con la semana clicable al
lado. Nunca hay dos capas abiertas a la vez.
Tampoco está en `prototipo/`: la referencia son las capturas y la spec.

---

## Rediseño desde cero — no heredar el sistema actual
El repo tiene hoy una escala `primary` azul (`#0ea5e9`…) y tres clases de componente
(`.btn-primary`, `.btn-secondary`, `.card`) con estética "Tailwind por defecto".
**Todo eso se sustituye, no se fusiona.**

- `tailwind.config.js` → **reemplazar** `theme.extend.colors` completo.
- `src/index.css` → **reemplazar** el bloque `@layer components` completo y el `@layer base`.
- No queda ninguna clase `primary-*`, `bg-gray-50`, `text-gray-900`, `rounded-lg`, `shadow-md` del diseño viejo.

Ver `design-tokens.md` para el before → after token a token.

## Qué cambia
- Identidad: la app pasa a llamarse **¡Ñam!** (antes "Menú Semanal" / "WeeklyMenu" en copy).
- Paleta: azul genérico → verde mercado + crema + acentos rojo/amarillo.
- Tipografía: system/sans por defecto → **Baloo 2** (titulares y UI) + **Nunito Sans** (texto).
- Estilo de superficie: sombras difusas → **bordes marcados (2–3 px) + sombra dura desplazada**.
- Botones: rectángulos redondeados → **píldoras** (`rounded-full`).
- `MenuAgendaView`: el día de hoy se destaca con tarjeta de borde negro, badge "HOY" y sombra dura;
  los días pasados se atenúan.
- Edición: el modo edición pasa a ser **de toda la semana** (banner oscuro fijo + estado "editando"),
  en lugar del lápiz por plato al hacer hover.
- `AddDishModal`: selects nativos → **chips seleccionables**; en móvil ocupa pantalla completa.
- Se añaden estados que hoy no están diseñados: vacío, error y carga.

## Qué NO cambia (crítico)
- **Nada de lógica.** No tocar hooks, `useState`, handlers, props ni firmas de componentes.
- **Nada de datos.** No tocar `src/lib/supabase.ts`, `AuthProvider`, RPCs
  (`redeem_invite_and_create_household`, `join_household`), ni `supabase/`.
- **Nada de reglas de negocio.** `src/utils/menuGenerator.ts`, `catalogCheck.ts`, `analytics.ts`,
  `errorMessages.ts` y `src/types/index.ts` se quedan exactamente como están.
- **Nada de flujo.** `AuthGate` mantiene el mismo árbol de decisión
  (loading → LoginScreen → error de hogar → OnboardingScreen → App).
- Los eventos de analítica (`trackEvent`) se disparan en los mismos puntos.
- El copy en **español (España)** se mantiene salvo donde este bundle indique un texto nuevo.

> **No romper la funcionalidad existente.** Si un cambio visual obliga a tocar estado o lógica,
> páralo y coméntalo antes de implementarlo. Un rediseño que rompe el guardado de platos
> o el login es un rediseño fallido.

## Stack objetivo
| | |
|---|---|
| Framework | React 18 + TypeScript |
| Build | Vite |
| Estilos | Tailwind CSS (utilidades) + clases de componente en `src/index.css` |
| Backend | Supabase (intocable) |

## Convenciones
- **Tailwind first**: utilidades en el JSX. Solo se crea una clase en `@layer components`
  cuando el patrón se repite en 3+ sitios (botones, tarjetas, chips, inputs).
- **Componentes funcionales** con `export default`, igual que ahora.
- Sin librerías nuevas de UI, iconos ni animación. Los iconos van como SVG inline
  o desde `handoff/assets/` (ver `component-map.md`).
- Los emojis actuales (🌅 / 🌙) se sustituyen por **☀ / ☾** dentro de un círculo de color.
- Mobile-first: escribir la versión móvil y añadir `md:` / `lg:` encima.
- `focus:ring-2` se mantiene como patrón de foco (con el nuevo color).

## Contenido del bundle
| Archivo | Para qué |
|---|---|
| `design-tokens.md` / `tokens.json` | Sistema nuevo completo + before → after |
| `component-map.md` | Componente ↔ archivo real, qué cambia y anatomía |
| `specs/` | Spec por pantalla: medidas, estados, responsive |
| `specs/onboarding-v2.md` | **Encargo 1 (ronda 2)**: flujo de onboarding nuevo, de principio a fin |
| `specs/edit-day.md` | **Encargo 2 (ronda 2)**: editar el día, formato por día y selección de plato |
| `specs/navigation.md` | **Encargo 3**: navegación de tres destinos (móvil y escritorio) |
| `specs/feedback-button.md` | **Encargo 4**: botón de feedback en la cabecera y su hoja |
| `screenshots/` | Captura por pantalla y estado, móvil y escritorio |
| `assets/` | Iconos SVG nuevos |
| `accessibility.md` | Contraste, foco, targets, jerarquía |
| `animations.md` | Duraciones, easings, microinteracciones |
| `CHANGELOG-visual.md` | Antes → después de un vistazo |
| `prototipo/` | Prototipo HTML clicable (referencia de comportamiento) |

## Orden de implementación sugerido
1. `tailwind.config.js` + `src/index.css` (tokens y clases base) + fuentes en `index.html`.
2. `LoginScreen` (valida la paleta con poca superficie).
3. `OnboardingScreen` — **flujo nuevo**, ver `specs/onboarding-v2.md`.
4. `MenuAgendaView` + `DishEditor` (el grueso) — **ver `specs/edit-day.md`** para la edición.
5. `AddDishModal`, `CatalogChecklist`, `AuthGate` (estados).
6. `BottomNav` + pestañas de cabecera (`specs/navigation.md`) y `FeedbackSheet` (`specs/feedback-button.md`).
5b. Catálogo y **Familia** (ambas viven en `src/App.tsx`).
6. Repaso de accesibilidad y animaciones.
