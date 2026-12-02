# Spec — Onboarding v2 (encargo 1)

Archivo: `src/components/OnboardingScreen.tsx` (+ nueva pantalla de bifurcación, ver §0)
Sustituye a `specs/onboarding-screen.md`, que queda obsoleta.
Capturas: `onboarding-v2-mobile-01-via.png` … `onboarding-v2-mobile-08-unirse.png`
Referencia viva: `Home Propuestas.dc.html`, turno 3 (ids `3a`, `3b`, `3c`, `3d`, `3o`, `3f`, `3p`, `3h`).

> Este flujo **no está en el prototipo clicable**. La referencia de comportamiento son las
> capturas y este documento.

## Por qué cambia

El onboarding anterior prometía "3 pasos" y luego pedía cosas que no estaban en ninguno de los tres;
el código de la beta no aparecía por ningún lado; y las reglas se mostraban todas siempre, incluso
las que no aplican. La estructura nueva:

| Pantalla | Numerada | Contenido |
|---|---|---|
| Bifurcación (§0) | No | Crear un hogar / Unirme a un hogar |
| Crear un hogar (§1) | No | Nombre de la casa + código de la beta |
| Paso 1 (§2) | 1 de 3 | Estructura de las comidas |
| Paso 2 (§3) | 2 de 3 | Reglas de la semana |
| Paso 3 (§4) | 3 de 3 | Platos de base |
| Unirse (§5) | No | Código de 6 dígitos |

**La numeración sólo cubre la configuración de la casa.** Quien se une no ve ningún "paso N de 3".

## Fuera de alcance (retirado del diseño anterior)

- **Selector de inicio de semana.** La semana es siempre lunes → domingo. No hay chips Sábado/Domingo/Lunes.
- **Roles.** Todos los miembros de la casa son iguales; el onboarding no menciona admin.
- **Tarjeta "usar los platos de siempre" vs. "elegirlos yo".** Sustituida por el paso 3: se propone
  un catálogo y se descarta lo que no se coma (§4).
- **Contador "X de 20 mínimos".** Sustituido por la línea de recuento de §4.

---

## §0 Bifurcación — `3a`

Captura: `onboarding-v2-mobile-01-via.png`

Fondo `crema-100`, `px-5.5 pt-6.5 pb-7.5`, `flex flex-col gap-5.5`. Escritorio `max-w-md` centrado.

- Logotipo "¡Ñam!" 44 px 800 `rojo-500`, `rotate-[-3deg]`, centrado.
- Debajo, `Hola, {email}` 15 px 700 Nunito Sans `tinta-500`.
- H1 centrado 22 px 800 `leading-[1.2]`: **¿Empiezas una casa nueva o te unes a una?**
- Dos tarjetas, `gap-3`. **Sin preselección**: son dos caminos, no un radiogroup.

### Tarjeta primaria — Crear un hogar
`bg-white border-[3px] border-tinta-900 rounded-card p-4.5 shadow-pop` (6 px 6 px 0 `crema-200`).
- Icono: círculo 44 px `bg-verde-500`, glifo `＋` 22 px blanco.
- Título 19 px 800. Descripción 13 px 700 Nunito Sans `tinta-500`:
  "Planifica comidas sanas, en 2 minutos todo listo para empezar."
- CTA `.btn-primary w-full`, **alto fijo 56 px** (`min-h-14`, `box-border`), texto 17 px 800: "Crear un hogar".

### Tarjeta secundaria — Unirme a un hogar
`bg-white border-2 border-crema-300 rounded-card p-4.5`, sin sombra.
- Icono: círculo 44 px `bg-crema-200`, glifo `⌂` 20 px.
- Título 19 px 800. Descripción: "Necesitas el código de 6 dígitos de la casa, pídelo a los otros miembros."
- CTA secundario, **mismo alto de 56 px** que el primario:
  `bg-crema-100 border-[3px] border-tinta-900 text-tinta-900 rounded-full shadow-[4px_4px_0_#f0e2c8]`,
  texto 17 px 800: "Unirme a mi hogar".
  **No usar el `.btn-secondary` de borde fino**: en pruebas se leía como etiqueta, no como botón.
  Al pulsar, `translate-y-[2px]` y sombra a 0 (patrón general de botones).

Cada tarjeta declara el coste de su camino ("2 minutos" / "un código"): es la razón de ser de esta
pantalla y no debe perderse al reescribir copy.

> Se evaluó una alternativa con segmentado Crear/Unirme y campos debajo (`3q` en el canvas).
> **Descartada por ahora**: una pestaña no puede explicar el trabajo que hay detrás de cada vía.
> Reabrir sólo si la beta muestra confusión aquí.

---

## §1 Crear un hogar — `3b`

Captura: `onboarding-v2-mobile-02-crear.png`

Cabecera: botón atrás circular 44 px (`bg-white border-2 border-crema-300`, glifo `‹`) +
etiqueta `CREAR UN HOGAR` 12 px 800 `tinta-300` `tracking-[0.08em]`. **Sin barra de progreso.**

- H1 26 px 800: "Tu casa". Subtítulo 14 px 700 `tinta-500`: "El plan semanal de comidas, sin preocupaciones".
- Campo **NOMBRE DE LA CASA**: `.label-nam` + `.input-hero` (borde 3 px `tinta-900`, radio 20 px,
  20 px 800, sombra dura 5 px).
- Campo **CÓDIGO DE LA BETA**: mismo input. Formato libre en mayúsculas, `letter-spacing:0.18em`.
  - Estado inválido: borde 2 px `rojo-500` (sin sombra) + `.error-nam` debajo con círculo `!` de 20 px
    en `rojo-100`, texto 13,5 px 700 `rojo-600`: "Este código no nos suena. Revísalo o ponte en contacto con nosotros." (`role="alert"`).
  - Ayuda permanente 13 px 700 `tinta-500`: "Por ahora esta app está disponible sólo por invitación.
    Si no lo tienes, pide el código de la beta al equipo de ¡Ñam!"
- CTA "Seguir": deshabilitado (`bg-crema-400 text-crema-100`) hasta que **ambos** campos son válidos.

**Por qué aquí:** el código se valida antes de invertir tiempo en reglas y platos. Si es inválido,
nadie pierde tres pasos de trabajo. La validación del código contra el backend ocurre al pulsar
"Seguir", no al teclear.

---

## §2 Paso 1 · estructura de las comidas — `3c`

Captura: `onboarding-v2-mobile-03-paso1.png`

Cabecera: atrás 44 px + barra de progreso de 3 segmentos (`h-1.5 rounded-full gap-1.5`;
hechos `verde-500`, pendientes `crema-300`) + `CASA JG · PASO 1 DE 3` 12 px 800 `tinta-300`.
**El nombre de la casa va en la etiqueta de paso**, para confirmar dónde se está configurando.

- H1 26 px 800: "¿Cómo son tus comidas?"
- Subtítulo 14 px 700 `tinta-500`: "Así la propuesta de platos semanales se adapta a tus gustos.
  Siempre podrás cambiarlo en los ajustes."

### "En la comida quiero…" (radiogroup vertical)
Encabezado 19 px 800. Tres filas `gap-2`, cada una `rounded-2xl p-3.25 flex items-center gap-3 min-h-12`:
- Inactiva: `bg-white border-2 border-crema-300`, radio círculo 22 px `border-2 border-crema-400`.
- Activa: `border-[3px] border-tinta-900 shadow-pop-sm`, radio 22 px `bg-verde-500` con ✓ blanco 13 px.
- Título 16 px 800 + ejemplo 13 px 700 Nunito Sans `tinta-500`:
  | Opción | Ejemplo |
  |---|---|
  | Plato único | Arroz a la cubana, lentejas, cocido… |
  | Primero y segundo | Ensalada y merluza, sopa y filete… |
  | **Indistinto** (por defecto) | Unos días uno, otros dos. Más variedad. |
- "Indistinto" lleva badge `RECOMENDADO`: 12 px 800 `verde-700` sobre `verde-100`, píldora `px-2 py-0.5`.

### "En la cena quiero…" (dos opciones en fila)
`flex gap-2.5`, cada opción `flex-1`, **alto mínimo 64 px**, `box-border`, contenido en columna
centrada (`flex flex-col items-center justify-center gap-0.5 p-2`) — no `text-align` sobre padding,
para que ambas casen exactamente al cambiar de borde 2 px a 3 px.
- Título 16 px 800; ejemplo 12,5 px 700 `tinta-500`: "Ej: Tortilla francesa" / "Ej: Brócoli y tortilla".
- Activa = `border-[3px] border-tinta-900 shadow-pop-sm`.
- **Esta elección condiciona §3**: con "Dos platos" aparece la regla de verdura.

CTA `.btn-primary w-full`: "Seguir a las reglas".

---

## §3 Paso 2 · reglas de la semana — `3d` (un plato) y `3o` (dos platos)

Capturas: `onboarding-v2-mobile-04-paso2.png`, `onboarding-v2-mobile-05-paso2-verdura.png`

Cabecera igual, `PASO 2 DE 3`, dos segmentos verdes.
H1 "¿Qué comes cada semana?" + el mismo subtítulo de §2.

### Tarjeta de contadores
Una sola `bg-white border-2 border-crema-300 rounded-[20px] overflow-hidden`, filas separadas por
`h-0.5 bg-crema-200` (divisor, no borde por fila).

| Regla | Sufijo | Valor por defecto |
|---|---|---|
| Pescado al menos… | días a la semana | 2 |
| Legumbre al menos… | comidas a la semana | 1 |
| Pasta como mucho… | veces a la semana | 2 |

Cada fila: `flex items-center justify-between gap-3 py-3.5 px-4`.
- Etiqueta 16 px 800 + sufijo 12,5 px 700 Nunito Sans `tinta-500`.
- Stepper: `−` círculo 44 px `border-2 border-crema-300`, texto 22 px 800 `tinta-600`;
  número 22 px 800 con `min-w-6` centrado; `＋` círculo 44 px `bg-tinta-900 text-crema-100`.
- Rango **1–7**. En el límite el botón se atenúa (`opacity-40`, `disabled`), **no desaparece**.
- Los valores por defecto son la recomendación: nadie tiene que tocar nada para seguir.

### Regla condicional — "Verdura en todas las cenas"
Sólo existe si en §2 se eligió **cena de dos platos**.
`bg-white border-2 border-crema-300 rounded-[20px] p-4`, `flex items-center justify-between gap-3.5`:
- Título 16 px 800; ayuda 12,5 px 700 `tinta-500`: "Uno de los dos platos de la cena será verdura."
- Interruptor 64×38 px, pista `bg-verde-500` cuando está activo (lo está por defecto), pomo 30 px blanco.
- **Misma tarjeta blanca que el resto, sin destacado ni badge "nueva"**: es una regla más.
- Con cena de un plato **no se pinta deshabilitada: no se pinta**. El resto de la pantalla no se mueve.

### "En la cena, nada de…"
`bg-white border-2 border-crema-300 rounded-[20px] p-4`.
Título 16 px 800 + ayuda 12,5 px "Puedes marcar varios o ninguno."
Chips multiselección `flex flex-wrap gap-2`, alto mín. 44 px, 15 px 800, `px-4 py-2.25`:
`Pasta` (marcado por defecto), `Arroz`, `Patata`, `Carne`, `Legumbre`.
Marcado = `bg-verde-500 border-2 border-verde-500 text-white` con ✓ delante.

CTA `.btn-primary w-full`: "Seguir a los platos".

---

## §4 Paso 3 · platos de base — `3f`

Captura: `onboarding-v2-mobile-06-paso3.png`

Cabecera con los tres segmentos verdes, `PASO 3 DE 3`.
- H1 26 px 800: "Tus platos de base".
- Subtítulo 14 px 700 `tinta-500` `leading-[1.4]`: "Platos fáciles y saludables que iremos combinando
  en planes semanales. Quita, añade o déjalo tal cual. Podrás editar más adelante."

### Indicador de suficiencia (elemento reutilizado, dos estados)
`rounded-2xl px-3.5 py-3`, en columna con `gap-2`:

| | Suficiente | Insuficiente (§4b) |
|---|---|---|
| Fondo | `verde-100` | `amarillo-100` + borde 2 px `amarillo-500` |
| Icono | círculo 26 px `verde-500`, ✓ blanco | círculo 26 px `amarillo-500`, `!` tinta |
| Texto | 14 px 800 `verde-700` "44 platos · suficientes para tus semanas" | 14 px 800 `amarillo-700` "Faltan 7 cenas de verdura" |

Segunda línea, separada por `border-t-2` del mismo tono, `min-h-9`,
`flex items-center justify-between`:
- Izquierda 13 px 700: "Calculado con tus reglas" / "Añádelas o pide menos verdura".
- Derecha **"Cambiar reglas"**, 13,5 px 800 subrayado, target 44 px. Vuelve al paso 2
  **conservando los descartes hechos aquí**. Disponible siempre, en los dos estados.

### Filtros
`flex flex-wrap gap-2` — **envuelven a una segunda fila, nunca carrusel horizontal**.
Lista fija de ingredientes, mismo orden en toda la app:
`Todos` · `Verdura` · `Carne` · `Pescado` · `Pasta` · `Arroz` · `Legumbre`.
Chips **al tamaño de los de la pantalla Platos**: `px-3.5 py-1.5`, 13 px 800, borde 2 px, píldora.
Activo `bg-tinta-900 text-crema-100`. **Sin cifras dentro del chip.**

### Lista de platos
`flex flex-col gap-2`, cada fila `rounded-2xl px-3.5 py-3 min-h-14 flex items-center gap-3`:
- Activo: `bg-white border-2 border-crema-300`; nombre 16 px 800; ingrediente 12,5 px 700 `tinta-500`
  (**sólo el ingrediente**: `Legumbre`, `Pescado`, `Verdura` — no "comida y cena").
  Botón derecho: círculo 44 px `bg-verde-500` con ✓.
- Descartado: `bg-crema-100 border-2 border-dashed border-crema-300`, nombre `line-through tinta-400`,
  ayuda "Descartado · toca para recuperarlo", círculo 44 px blanco con `＋`.
- **Toda la fila es el control**: un toque descarta o recupera. Sin submenús, sin swipe.

Última fila, **siempre presente**, independientemente del filtro y de si faltan platos:
`bg-white border-[3px] border-dashed border-tinta-900 rounded-2xl min-h-14`,
título "Añadir un plato mío" + ayuda "Uno que no esté en la lista",
círculo 44 px `bg-tinta-900 text-crema-100` con `＋`. Abre `AddDishModal`.
El borde discontinuo la distingue de un plato real.

### Recuento
Línea de texto centrada bajo la lista, 13 px 700 `tinta-500`: **"44 de 50 platos"**.
En el estado insuficiente: "37 de 50 platos · 7 de verdura para cenar".
Es informativa: sin `role="button"`, sin `cursor-pointer`.

### Pie
`border-t-2 border-crema-200 bg-white px-5.5 pt-3.5 pb-6.5`, sticky en móvil.
Sólo el CTA `.btn-primary w-full`: **"Empezar con estos platos"**.
Todo viene aceptado por defecto: quien no quiera entretenerse pulsa y entra.

## §4b Paso 3 con platos insuficientes — `3p`

Captura: `onboarding-v2-mobile-07-paso3-faltan.png`

Mismo layout. **No hay tarjeta de bloqueo ni botones de "suavizar reglas".** Los tres cambios:
1. El indicador pasa a amarillo y cuenta lo que falta (tabla de §4).
2. El chip del ingrediente afectado se tiñe (`bg-amarillo-100 border-2 border-amarillo-500 text-amarillo-700`)
   **en su posición fija** — el orden de los ingredientes nunca cambia.
3. El CTA queda deshabilitado (`bg-crema-400 text-crema-100`). Sin texto explicativo debajo:
   el aviso amarillo ya lo dice.

Las dos salidas son el enlace "Cambiar reglas" y la fila "Añadir un plato mío", ambas ya presentes
en el caso feliz. El usuario sigue viendo sus platos en lugar de un cartel.

---

## §5 Unirse a un hogar — `3h`

Captura: `onboarding-v2-mobile-08-unirse.png`

Cabecera: atrás 44 px + `UNIRME A UN HOGAR`. **Sin barra de progreso** (no es un paso de 3).
- H1 26 px 800: "El código de la casa".
- Subtítulo 14 px 700 `tinta-500`: "Seis dígitos. Los tiene cualquiera que ya esté dentro,
  en la pantalla Familia."
- Seis casillas de 44×60 px, `rounded-[14px]`, 26 px 800, `bg-white border-[3px] border-tinta-900`;
  separador de 10 px entre la 3ª y la 4ª. La casilla con foco: `border-2 border-verde-500` + caret.
  `inputMode="numeric"`, `autoComplete="one-time-code"`, pegar el código reparte los dígitos.
- CTA `.btn-primary w-full`: "Entrar en la casa" (deshabilitado hasta los 6 dígitos).

**El código familiar pasa a 6 dígitos.** Pendiente de confirmar con backend si los códigos
existentes (8 dígitos) migran o conviven ambos formatos; si conviven, la máscara debe aceptar 8.

---

## Estados (todas las pantallas)

| Estado | Tratamiento |
|---|---|
| Hover en tarjeta/chip/fila | `bg-crema-100` |
| Focus | `ring-2 ring-verde-500 ring-offset-2` |
| Activo (pulsado) | `translate-y-[2px]`, sombra dura a 0; filas `scale-[0.99]` |
| Deshabilitado | `bg-crema-400 text-crema-100 cursor-not-allowed`, `aria-disabled` |
| Cargando | CTA con anillo de 18 px y su verbo en gerundio ("Creando la casa…", "Entrando…") |
| Error de campo | `.error-nam` bajo el campo, `role="alert"`; borde del input a `rojo-500` |
| Vacío | no aplica (formularios) |

## Accesibilidad

- Radiogroups (§2) y multiselección (§3) con `role="radiogroup"` / `role="group"` y
  `aria-checked` / `aria-pressed`. Los chips son `<button type="button">`, no `<div>`.
- Steppers: `aria-label` completo ("Pescado al menos, 2 días a la semana"),
  `aria-live="polite"` en el número.
- Interruptor de verdura: `role="switch"` + `aria-checked`.
- Ningún target por debajo de 44 px. Los chips de filtro miden 33 px de alto: **ampliar el área
  táctil con `py` adicional o `after:absolute` hasta 44 px**, sin cambiar el aspecto.
- Filas de plato: `<button>` con `aria-pressed` (activo/descartado) y nombre + ingrediente en el
  nombre accesible.
