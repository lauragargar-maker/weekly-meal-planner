# Handoff del rediseño: Claude Design → Claude Code

Guía para pasar el rediseño de la UI de **WeeklyMenu** desde Claude Design a Claude Code
con la máxima fidelidad y sin tocar la funcionalidad.

Stack objetivo (detectado en el repo): **React 18 + TypeScript + Vite + Tailwind CSS + Supabase + react-router-dom + date-fns**.

---

## 1. Antes de exportar: enlaza el repo, pero solo para la ESTRUCTURA

> **Rediseño completo:** NO se hereda el sistema visual actual. Paleta, tipografía, espaciado y UI
> se rehacen desde cero. El código actual solo sirve para entender la **arquitectura**.

Sigue mereciendo la pena enlazar el repo en Claude Design, pero por un motivo distinto al habitual.
El enlace aporta dos cosas y solo quieres una:

- **Estructura (SÍ heredar):** árbol de componentes, archivos reales, props, tipos, flujo de datos
  y stack. Esto hace que el handoff mapee limpiamente a tus componentes y que la funcionalidad no
  se rompa.
- **Sistema visual (NO heredar):** la escala `primary`, las clases `btn-primary` / `btn-secondary`
  / `card` de `src/index.css`, la tipografía y el espaciado actuales. Todo esto se **reemplaza**.

Por eso, al enlazar, indícale explícitamente que **use el código solo para la estructura y el mapeo
de componentes, e ignore/reemplace el sistema visual existente**. El resultado sigue siendo un spec
estructurado (árbol de componentes + tokens NUEVOS + jerarquía de layout) que Claude Code consume
sin adivinar desde una imagen — pero con un lenguaje visual completamente nuevo.

---

## 2. Qué pedirle a Claude Design (prompt listo para copiar)

> Estás preparando un **handoff bundle** para que Claude Code aplique un **rediseño visual
> completo** sobre un repositorio existente. **Solo cambia la capa visual: no modifiques la lógica,
> el estado, las props, las llamadas a Supabase ni el flujo de datos.**
>
> **Importante — rediseño desde cero:** NO heredes el sistema de diseño actual del repo. La paleta,
> la tipografía, el espaciado y las clases de componente actuales (`primary`, `btn-primary`,
> `btn-secondary`, `card`) deben **reemplazarse por completo** por el nuevo diseño. Usa el código
> existente únicamente para entender la **estructura de componentes y el mapeo a archivos**, no
> para heredar estilos.
>
> **Stack de destino:** React 18 + TypeScript + Vite + Tailwind CSS. Estilado con utilidades de
> Tailwind y clases de componente en `src/index.css`. Backend Supabase (no lo toques).
>
> **Genérame un bundle de handoff que contenga:**
>
> 1. **`handoff/README.md`** — resumen del rediseño: qué cambia visualmente y qué NO debe
>    cambiar; el stack objetivo; convenciones (Tailwind first, componentes funcionales,
>    export default); y una nota explícita de "no romper la funcionalidad existente".
> 2. **`handoff/design-tokens.md`** (o `tokens.json`) — el **sistema de diseño NUEVO completo**:
>    paleta nueva (reemplaza por completo la escala `primary` actual), tipografía nueva (familias,
>    tamaños, pesos, line-height), escala de espaciado, radios, sombras, z-index y transiciones.
>    Indica a Claude Code que **SUSTITUYA, no fusione**: debe reemplazar `theme.extend.colors` en
>    `tailwind.config.js` y el bloque `@layer components` de `src/index.css`. Incluye un
>    **before → after** de cada token/clase para que sepa exactamente qué eliminar del diseño viejo.
> 3. **`handoff/component-map.md`** — tabla que relacione cada componente/pantalla del diseño
>    con mi archivo real: `OnboardingScreen`, `LoginScreen`, `AuthGate`, `MenuAgendaView`,
>    `DishEditor`, `AddDishModal`, `CatalogChecklist`. Para cada uno: qué cambia, qué se mantiene
>    igual, y anatomía del componente (estructura de elementos + clases Tailwind).
> 4. **`handoff/specs/` — specs por pantalla** con medidas concretas: layout, spacing,
>    tipografía, colores por elemento, estados (default / hover / focus / activo / deshabilitado
>    / vacío / cargando / error) y **variantes responsive (móvil y escritorio)**. La app es
>    mobile-first, así que documenta ambos breakpoints. Ojo especial a `MenuAgendaView`, que en
>    escritorio reparte los 7 días en dos filas (4 + 3).
> 5. **`handoff/screenshots/`** — captura de cada pantalla y de cada estado relevante, en móvil y
>    escritorio, con nombres claros (`menu-agenda-desktop-default.png`, `add-dish-modal-mobile.png`…).
> 6. **`handoff/assets/`** — iconos, ilustraciones o imágenes nuevas exportadas (SVG preferido),
>    listadas y referenciadas desde los specs.
> 7. **`handoff/accessibility.md`** — contraste, focus rings (ya uso `focus:ring-2`), tamaños de
>    toque, jerarquía de encabezados y estados accesibles.
> 8. **`handoff/animations.md`** — transiciones, duraciones, easings y microinteracciones.
> 9. **`handoff/CHANGELOG-visual.md`** — lista breve de "antes → después" por componente para
>    revisar de un vistazo qué cambió.
>
> Usa el spec estructurado nativo (árbol de componentes + tokens + jerarquía) y añade estos
> archivos legibles por humanos. Prioriza referenciar mis tokens y componentes existentes en vez
> de introducir nombres nuevos.

---

## 3. Archivos que deberías esperar como output

Bundle nativo de "Send to Claude Code" (lo genera Claude Design automáticamente):

- Spec de estructura de componentes (machine-readable) que Claude Code lee directamente.
- Los tokens de diseño realmente usados en el lienzo.
- La jerarquía de layout.
- Assets referenciados + capturas de cada estado.
- Un README que indica el stack y las convenciones.

Más los documentos legibles que pides explícitamente arriba:

```
handoff/
├── README.md                 # qué cambia / qué NO / stack / convenciones
├── design-tokens.md          # tokens mapeados a tailwind.config.js e index.css
├── component-map.md          # diseño ↔ mis archivos reales + anatomía
├── specs/                    # medidas por pantalla y estado (móvil + escritorio)
│   ├── onboarding.md
│   ├── login-auth.md
│   ├── menu-agenda.md
│   ├── dish-editor.md
│   ├── add-dish-modal.md
│   └── catalog-checklist.md
├── screenshots/              # PNG por pantalla/estado/breakpoint
├── assets/                   # SVG/PNG de iconos e ilustraciones
├── accessibility.md
├── animations.md
└── CHANGELOG-visual.md
```

---

## 4. Recomendaciones clave para que salga fiel

- **Enlaza el repo, pero solo para la estructura.** El mapeo a tus archivos reales mejora mucho;
  el sistema visual se rehace desde cero (díselo explícitamente).
- **Tokens = reemplazo, no merge.** El nuevo diseño debe *sustituir* `theme.extend.colors` en
  `tailwind.config.js` y el `@layer components` de `src/index.css`. Pide un before→after para que
  no quede color ni clase del diseño viejo suelta.
- **Token-first, aún más crítico al cambiar todo.** Define primero el sistema nuevo como fuente
  única de verdad (tokens + clases base) y que todos los componentes lo consuman. Así el rediseño
  es consistente y no aparecen restos del estilo anterior.
- **Deja por escrito el "no tocar":** lógica de `menuGenerator.ts`, `catalogCheck.ts`, Supabase,
  auth y las props/tipos de `src/types`.
- **Exige estados y responsive**, no solo la vista "feliz": vacío, cargando, error, hover, focus.
- **Pide capturas de referencia**: Claude Code las usa para autoverificar el resultado contra el diseño.
- Cuando pases a Claude Code, dile que trabaje **componente a componente** y que corra `npm run lint`
  y `npm run build` tras cada uno para no romper tipos.

---

## Fuentes
- [Claude Design to Claude Code: AI Design Handoff — claudefa.st](https://claudefa.st/blog/guide/mechanics/claude-design-handoff)
- [Claude Design to Claude Code: AI Design Handoff — Pilot Shell](https://pilot-shell.com/blog/claude-design-handoff)
- [How to Actually Use Claude Design — AI For Developers](https://aifordevelopers.substack.com/p/how-to-actually-use-claude-design)
- [From Prompt to Pull Request: Claude Design, Claude Code & GitHub — DEV](https://dev.to/bilelsalemdev/from-prompt-to-pull-request-using-claude-design-claude-code-and-github-together-3m00)
- [Claude Design and the New Design-to-Code Loop — myclaw.ai](https://myclaw.ai/blog/claude-design)
- [Claude Code Best Practices — Anthropic Engineering](https://www.anthropic.com/engineering/claude-code-best-practices)
