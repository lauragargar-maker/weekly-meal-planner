# Mapa de componentes

Cada pantalla del diseño ↔ su archivo real en el repo.
**Regla general para todos: cambia el JSX de presentación (className, wrappers, iconos, copy señalado). No cambia nada de estado, props, handlers ni llamadas a Supabase.**

| Diseño | Archivo | Spec | Capturas |
|---|---|---|---|
| Acceso | `src/components/LoginScreen.tsx` | `specs/login-screen.md` | `login-*-default.png` |
| Puerta de acceso / estados | `src/components/AuthGate.tsx` | `specs/auth-gate.md` | `menu-agenda-desktop-states.png` |
| Configurar hogar (v2) | `src/components/OnboardingScreen.tsx` | `specs/onboarding-v2.md` | `onboarding-v2-mobile-01…08.png` |
| ↳ Bifurcación crear/unirse | `src/components/OnboardingScreen.tsx` (nueva vista previa a los pasos) | `specs/onboarding-v2.md` §0 | `onboarding-v2-mobile-01-via.png` |
| ↳ Código de la beta | `src/components/OnboardingScreen.tsx` | `specs/onboarding-v2.md` §1 | `onboarding-v2-mobile-02-crear.png` |
| ↳ Platos de base | `src/components/OnboardingScreen.tsx` | `specs/onboarding-v2.md` §4 | `onboarding-v2-mobile-06,07.png` |
| Plan semanal | `src/components/MenuAgendaView.tsx` | `specs/menu-agenda-view.md` | `menu-agenda-{desktop,mobile}-{default,edit}.png` |
| Cambiar un plato | `src/components/DishEditor.tsx` | `specs/dish-editor.md` | — |
| Añadir/editar plato | `src/components/AddDishModal.tsx` | `specs/add-dish-modal.md` | `add-dish-modal-{desktop,mobile}.png` |
| Mínimos del catálogo | `src/components/CatalogChecklist.tsx` | `specs/catalog-checklist.md` | — |
| Catálogo de platos (vista) | `src/App.tsx` | `specs/catalog.md` | `catalog-desktop-default.png` |
| Familia (código, miembros, ajustes) | `src/App.tsx` | `specs/familia.md` | `familia-desktop-admin.png`, `familia-mobile-{admin,miembro}.png` |
| ↳ Etiqueta de rol "ADMIN" | `src/App.tsx` (fila de miembro) | `specs/familia.md` §3 | rectangular 6 px, ámbar tenue — no es un botón |
| ↳ "Cerrar sesión" | `src/App.tsx` (bloque de ajustes) | `specs/familia.md` §4 | `<button>` con estilo de enlace verde subrayado |
| Navegación de tres destinos | `src/App.tsx` + nuevo `src/components/BottomNav.tsx` | `specs/navigation.md` | `nav-tres-destinos.png` |
| Botón de feedback (cabecera) | `src/App.tsx` (cabecera) | `specs/feedback-button.md` §1 | `feedback-mobile-01-boton.png` |
| Hoja de feedback | nuevo `src/components/FeedbackSheet.tsx` | `specs/feedback-button.md` §2 | `feedback-mobile-02-hoja.png` |

---

## OnboardingScreen — `src/components/OnboardingScreen.tsx`

> **Actualizado (encargo 1, ronda 2).** La spec vigente es `specs/onboarding-v2.md`.
> `specs/onboarding-screen.md` queda obsoleta.

**Cambia la estructura del flujo, no sólo el estilo.** Ahora son seis vistas dentro del mismo
componente, y sólo tres van numeradas:

| Vista | Numerada | Qué pide |
|---|---|---|
| Bifurcación | No | Crear un hogar / Unirme a un hogar (sin preselección) |
| Crear un hogar | No | Nombre de la casa + **código de la beta** (se valida aquí, antes de los pasos) |
| Paso 1 de 3 | Sí | Estructura de las comidas (plato único / primero y segundo / indistinto; cena de uno o dos platos) |
| Paso 2 de 3 | Sí | Reglas: 3 contadores (rango 1–7) + exclusiones de cena + **regla de verdura sólo si la cena es de dos platos** |
| Paso 3 de 3 | Sí | Platos de base: descartar tocando la fila, filtros por ingrediente, "Añadir un plato mío" al final |
| Unirse | No | Código de 6 dígitos |

**Se retira:** selector de inicio de semana (la semana es lunes → domingo), tarjeta
"usar los platos de siempre / elegirlos yo", contador "X de 20 mínimos", y toda mención de roles.

**Se añade:** enlace **"Cambiar reglas"** colgado del indicador de platos, disponible siempre y en
los dos estados (suficientes / insuficientes), que vuelve al paso 2 conservando los descartes.

**Sigue sin cambiar:** los handlers, las RPC (`redeem_invite_and_create_household`, `join_household`),
el árbol de `AuthGate` y los eventos de analítica. Si el nuevo flujo necesita un estado más
(la vista activa dentro del onboarding), es estado **de UI local**: no toca datos ni lógica de negocio.
Cualquier necesidad que vaya más allá — párala y coméntala antes.

---

## LoginScreen — `src/components/LoginScreen.tsx`

**Cambia:** fondo `bg-gray-50` + tarjeta blanca → **fondo `bg-verde-500` a sangre**, sin tarjeta;
H1 "Menú Semanal" → logotipo **"¡Ñam!"** 54/72 px en `amarillo-500` rotado −3° con sombra de texto;
input píldora blanca; CTA `.btn-dark`; estado "enviado" con círculo amarillo de 96 px.

**Se mantiene:** `email`, `sending`, `sent`, `error`; `signInWithEmail`; `trackEvent('login_link_requested')`
en el submit (antes de resolver); `translateError`; `type="email" required`; el botón "Usar otro email".

**Anatomía**
```jsx
<div className="min-h-screen bg-verde-500 flex items-center justify-center p-7">
  <div className="w-full max-w-[460px] text-white">
    <h1 className="text-[54px] md:text-[72px] font-extrabold -rotate-3 text-amarillo-500
                   [text-shadow:4px_4px_0_rgba(38,33,28,0.22)]">¡Ñam!</h1>
    <p className="mt-3 text-[19px] md:text-[22px] font-bold text-verde-100 leading-[1.35]">…</p>
    <form className="mt-11">
      <label className="label-nam !text-verde-100" htmlFor="login-email">Tu correo</label>
      <input id="login-email" type="email" required
             className="w-full bg-white rounded-full px-5 py-4 text-base font-bold font-sans text-tinta-900
                        focus:outline-none focus:ring-2 focus:ring-tinta-900" />
      {error && <p className="mt-2 text-sm font-bold text-amarillo-500">{error}</p>}
      <button type="submit" className="btn-dark w-full mt-3">Enviarme el enlace mágico</button>
    </form>
    <p className="mt-4 text-center text-sm font-bold text-verde-100">Sin contraseñas. Te llega un enlace y entras con un toque.</p>
  </div>
</div>
```

---

## AuthGate — `src/components/AuthGate.tsx`

**Cambia:** solo los tres bloques visuales (spinner, error de hogar). Spinner
`border-b-2 border-primary-600` → anillo de 56 px `border-4 border-crema-300 border-t-verde-500`;
tarjeta de error con borde 3 px `rojo-500` e icono circular en `rojo-100`.

**Se mantiene:** el árbol de decisión completo y en el mismo orden
(`loading` → `!session` → `!household && householdError` → `!household` → `<App household={household} />`),
`refreshHousehold`, `signOut`.

**Anatomía (carga)**
```jsx
<div className="min-h-screen bg-crema-100 flex items-center justify-center" role="status" aria-live="polite">
  <div className="text-center">
    <div className="mx-auto h-14 w-14 rounded-full border-4 border-crema-300 border-t-verde-500 animate-spin" />
    <p className="mt-4 text-base font-bold font-sans text-tinta-500">Montando vuestra semana…</p>
  </div>
</div>
```

---

## MenuAgendaView — `src/components/MenuAgendaView.tsx`

Es el componente con más cambio visual. Ver `specs/menu-agenda-view.md` para medidas y estados.

**Cambia:** `.card` envolvente eliminada (el fondo de página ya es crema); navegación de semana
con botones cuadrados de 36/44 px `rounded-xl`; tarjeta de día con borde 2 px sobre blanco;
**el día de hoy** usa `.card-hoy` + badge "HOY" amarillo rotado 4°; los días pasados a `opacity-[0.55]`;
`border-l-4` + emoji 🌅/🌙 → círculo de 44 px (`amarillo-500` con ☀ / `verde-500` con ☾) + etiqueta
"COMIDA"/"CENA" en 12 px mayúsculas; en móvil los días que no son hoy pasan a fila compacta
con chip de fecha; en modo edición las tarjetas pasan a borde discontinuo y cada plato es una fila
tocable (`amarillo-100` comida / `verde-50` cena).

**Se mantiene:** `itemsByDay`, `sortedDays`, el split `firstRowDays` (4) / `secondRowDays` (3),
las props `onUpdateDish`, `onAddNewDish`, `weekOffset`, `canAccessNextWeek`, `onNavigate`,
los `disabled` de las flechas, `formatDayName`/`formatDate`, los `aria-label` de navegación
y la estructura `starter`/`main`/`single`.

---

## DishEditor — `src/components/DishEditor.tsx`

**Cambia:** el `<select>` nativo se sustituye por un **bottom sheet** (móvil) / popover (escritorio)
con buscador y chips de filtro; el lápiz que aparecía en `hover` desaparece: en modo edición
**toda la fila del plato es tocable** y muestra ✎ permanente a la derecha; la opción
`+ Añadir plato nuevo…` del select pasa a ser un botón con borde discontinuo verde al pie del sheet.

**Se mantiene:** `editing`, `showAddModal`, `compatibleDishes` con todas sus reglas de filtrado
(día de finde, `meal_type`, no-pasta en cena, compatibilidad de `slot`), `CATEGORY_LABELS`,
`handleModalConfirm`, `handleModalClose`, cierre con `Escape`, foco al abrir.

> Si el sheet resulta demasiado trabajo en esta iteración, un fallback aceptable es mantener
> el `<select>` con estilo nuevo (`.input-nam`, borde `tinta-900`). Prioridad: no romper la selección.

---

## AddDishModal — `src/components/AddDishModal.tsx`

**Cambia:** móvil → hoja a pantalla completa (`z-30`, `bg-white`) en lugar de modal centrado;
escritorio → modal de 560 px, `bg-crema-100`, `rounded-sheet`; los cuatro `<select>`
(categoría, momento, tipo de día, ingrediente) → **grupos de chips** (radiogroup);
los dos radios "Solo esta vez / Guardar en el catálogo" → tarjetas seleccionables;
botón de cierre → círculo de 34/38 px; CTA "Confirmar" → `.btn-dark` "Guardar plato";
se añade "Borrar este plato" en `rojo-500` cuando se edita un plato existente.

**Se mantiene:** `name`, `mode`, `category`, `formMealType`, `dayType`, `mainIngredient`;
`trimmedName`, `isDuplicate`, `canProceed`, `canSubmit` y su lógica exacta; `handleSubmit`
con las dos ramas (`instance` / `persist`); autofoco del input; cierre con `Escape`;
cierre al pulsar el scrim con `stopPropagation` en el panel; los valores de las opciones
(`starter|main|single`, `lunch|dinner|both`, `anyday|weekday|weekendday`, ingredientes).

> Al pasar de `<select>` a chips, mantén el mismo estado y valores: los chips son
> `<button type="button" role="radio">` dentro de un `<div role="radiogroup" aria-label="…">`.

---

## CatalogChecklist — `src/components/CatalogChecklist.tsx`

**Cambia:** ✅/⬜ como texto → círculo de 24 px (`verde-500` con ✓ blanco / `crema-200` con borde);
se añade barra de progreso de 6 px por requisito; contenedor `.card`.

**Se mantiene:** `getCatalogRequirements(dishIdeas)`, el orden de `requirements`, `req.met/have/need`,
el `aria-hidden` en el icono. Ver `specs/catalog-checklist.md`.

---

## BottomNav — `src/components/BottomNav.tsx` (nuevo)

Componente **sólo de presentación**: recibe el destino activo y un `onNavigate`. No conoce rutas ni
datos. Tres destinos fijos en orden Semana · Platos · Familia; en escritorio no se renderiza
(`md:hidden`) y las mismas tres entradas viven como pestañas en la cabecera de `App.tsx`.

**Cambia:** el logotipo deja de navegar; el estado activo pasa a fondo `amarillo-100` + `rojo-600`
en móvil y subrayado `rojo-500` en escritorio; el inactivo sube a `tinta-500` (AA).

**Se mantiene:** el estado de vista que ya tiene `App.tsx` — la barra sólo lo lee y lo cambia.
Ver `specs/navigation.md`.

---

## FeedbackSheet — `src/components/FeedbackSheet.tsx` (nuevo)

Hoja baja (móvil) / modal de 460 px (escritorio) con tipo opcional (chips `bug|idea|otro`),
textarea obligatorio (mín. 4 caracteres), CTA "Enviar" y acuse de recibo **dentro de la misma hoja**.
Estado local: `type`, `message`, `sending`, `sent`, `error`. No toca datos del plan.

El envío añade automáticamente `screen`, `app_version`, `household_id` y `user_id` — exactamente lo
que promete la nota al pie de la hoja, nada más. Ver `specs/feedback-button.md`.

Se abre desde el **botón de la cabecera** (círculo 44 px, icono `assets/icon-feedback.svg`), presente
en las tres vistas de la app y ausente en acceso y onboarding.
