# Spec — Familia

Vista contenida en `src/App.tsx` (no tiene componente propio hoy).
Capturas: `familia-desktop-admin.png`, `familia-mobile-admin.png`, `familia-mobile-miembro.png`

**Qué cambia:** solo presentación. **Qué se mantiene:** `household.name`, `household.join_code`,
la lista de miembros, el RPC de compartir/unirse, el ajuste de inicio de semana y `signOut`.
Los permisos por rol ya existen: aquí solo se documenta cómo se ven.

---

## 1. Layout

### Móvil (<768 px)
- Fondo `crema-100`, `px-[22px] pt-4 pb-7`.
- Cabecera: nombre de la casa 24 px 800 + ✎ `tinta-300` a su derecha (solo admin);
  debajo, subtítulo 13 px 700 `tinta-300` Nunito Sans ("3 miembros · eres admin" /
  "3 miembros · María es la admin").
- Bloques en columna, `mt-4` / `mt-5` entre ellos: código → miembros → ajustes → cerrar sesión.

### Escritorio (≥1024 px)
- `max-w-[1280px] mx-auto`, `px-10 pt-7 pb-11`.
- Cabecera: nombre 30 px 800 + ✎ 20 px; subtítulo 15 px 700 `tinta-300`.
- `grid grid-cols-2 gap-6 items-start`, `mt-6`: **izquierda** tarjeta de código,
  **derecha** lista de miembros.
- Ajustes debajo, en una columna de `max-w-[620px]`, `mt-6`.

---

## 2. Tarjeta del código de la casa

### Admin
- `bg-amarillo-500`, `rounded-card` (22), `shadow-pop-sm` (`5px 5px 0 #f0e2c8`).
  Móvil `py-4.5 px-5`; escritorio `py-6 px-6.5`.
- Etiqueta "CÓDIGO DE LA CASA": 13 px 800 `amarillo-700` `tracking-[0.08em]`.
- Código: 32 px (escritorio 40) 800 `tinta-900`, `tracking-[0.08em]`, formateado en dos
  grupos de 4 ("6767 6767"). El valor real es `household.join_code`: solo se formatea al pintar.
- Botón "Compartir": `bg-tinta-900 text-crema-100 rounded-full`, móvil `px-4.5 py-2` 14 px 800 /
  escritorio `px-6 py-2.75` 15 px 800, `flex-none`.
- Pie: 13/14 px 700 Nunito Sans `amarillo-700`, "Con este código tu familia entra a ver el plan."
- **Nunca texto blanco sobre el amarillo** (ver `accessibility.md`).

### Miembro
- Misma caja pero `bg-white`, `border-2 border-crema-300`, sin sombra y **sin botón Compartir**.
- Etiqueta en `tinta-300`; el código se mantiene a 32 px 800 (es información útil, no una acción).

---

## 3. Lista de miembros
- Etiqueta de sección "MIEMBROS": 13 px 800 `tinta-300` `tracking-[0.08em]`.
- Filas `flex flex-col gap-2` (escritorio `gap-2.5`).
- Fila: `bg-white`, `border-2 border-crema-300`, `rounded-2xl`, móvil `py-3 px-4` /
  escritorio `py-3.5 px-4.5`, `flex items-center gap-3` (escritorio `gap-3.5`), alto mín. 56 px.
- Avatar: círculo 38 px (escritorio 42), inicial 800. Color rotando entre tres parejas fijas
  (por índice, no aleatorio): `amarillo-500`/`tinta-900`, `verde-100`/`verde-700`, `rojo-100`/`rojo-500`.
- Nombre 15/16 px 800; correo 12/13 px 700 Nunito Sans `tinta-300`.
- Etiqueta "ADMIN" (distintivo, **no** un control): `bg-amarillo-100 text-amarillo-700`,
  **`rounded-md` (6 px)** — deliberadamente rectangular para no leerse como botón, ya que
  todos los botones de ¡Ñam! son píldoras (`rounded-full`). Móvil 10 px 800 `px-1.75 py-0.75`;
  escritorio 11 px 800 `px-2 py-1`; `tracking-[0.1em]`, sin borde, sin sombra, sin estados
  de hover/focus y fuera del orden de tabulación.
- Regla de sistema: cualquier distintivo de estado o rol usa esquina de 6 px + relleno tenue;
  las píldoras quedan reservadas a acciones.

---

## 4. Ajustes de la casa
- Fila "La semana empieza en": `bg-white border-2 border-crema-300 rounded-2xl py-3 px-4`,
  `flex justify-between items-center`, 15/16 px 800, alto mín. 48 px.
- Valor a la derecha: `verde-500` + "›" cuando es pulsable (admin).
- **Miembro**: misma fila con `opacity-60`, valor en `tinta-500`, sin "›", no interactiva
  (`aria-disabled`), y debajo 12 px 700 `tinta-300`
  "Solo el admin puede cambiar los ajustes de la casa."
- "Cerrar sesión": **enlace de acción**, mismo patrón que "prefiero elegirlos a mano" del
  onboarding — 15 px 800 `verde-500`, `underline` con `underline-offset-4` y
  `decoration-2`. `px-3.5 py-2.75` para un target de 44 px. Centrado en móvil, alineado a la
  izquierda en escritorio. Es un `<button type="button">`, no un `<a>`.
  Hover `verde-700`; activo `scale-[0.98]`. No lleva relleno ni borde: no debe competir con
  "Compartir" ni con los CTAs sólidos de la pantalla.

---

## 5. Editar el nombre de la casa (solo admin)
- Al pulsar ✎ el título se sustituye por un input en línea:
  `flex gap-2 items-center` → input `flex-1 border-2 border-tinta-900 rounded-[14px] px-3 py-2`,
  20/24 px 800 **Baloo 2** (mantiene el aspecto de titular) + botón ✓
  `bg-verde-500 text-white rounded-xl px-3.5 py-2.25`.
- `Enter` confirma, `Escape` cancela; foco en el input al abrir con el texto seleccionado.

---

## 6. Estados

| Estado | Tratamiento |
|---|---|
| Default admin | tarjeta amarilla + Compartir + ✎ + ajustes activos |
| Default miembro | tarjeta blanca, sin Compartir, sin ✎, ajustes atenuados con nota |
| Hover fila de miembro | sin cambio (no es interactiva; la etiqueta ADMIN tampoco reacciona) |
| Hover "Cerrar sesión" | `text-verde-700`, subrayado se mantiene |
| Hover "Compartir" / ✓ | `bg-tinta-700` / `bg-verde-600` |
| Focus | `ring-2 ring-verde-500 ring-offset-2`; sobre la tarjeta amarilla `ring-tinta-900 ring-offset-amarillo-500` |
| Activo | `scale-[0.98]` en botones |
| Compartir OK | toast `bg-tinta-900` "Código copiado" (240 ms `pop`, 2200 ms visible) |
| Compartir sin `navigator.share` | fallback a copiar al portapapeles + mismo toast |
| Solo un miembro | la lista muestra únicamente al admin + nota 13 px 700 `tinta-300` "Comparte el código para que se una tu familia." |
| Cargando | 3 filas skeleton `h-14 rounded-2xl border-2 border-crema-300` con barra `bg-crema-200 animate-pulse`; el código como bloque `bg-amarillo-300 rounded-full h-9 w-48` |
| Error | `.card border-[3px] border-rojo-500` con el mensaje de `translateError` + `.btn-dark` "Reintentar", `role="alert"` |
| Guardando nombre | botón ✓ deshabilitado con anillo de 16 px; el input queda `readonly` |
| Error al guardar nombre | `.error-nam` bajo el input, el input mantiene el valor escrito |

---

## 7. Responsive — resumen

| | Móvil | Escritorio |
|---|---|---|
| Estructura | una columna | `grid-cols-2`: código \| miembros |
| Código | 32 px | 40 px |
| Avatar | 38 px | 42 px |
| Nombre de la casa | 24 px | 30 px |
| Compartir | `px-4.5 py-2` | `px-6 py-2.75` |
| Cerrar sesión | centrado, 15 px | alineado a la izquierda, 15 px |

## 8. Accesibilidad específica
- El nombre de la casa es el `h1` de la pantalla; "MIEMBROS" y "AJUSTES DE LA CASA"
  son `h2` visualmente pequeños (etiqueta), no `<p>`.
- La lista de miembros es un `<ul>`; la etiqueta ADMIN es texto real dentro del `<li>`
  (no un `<button>`, no `role="status"`); se lee como parte del nombre: "María, ADMIN".
- "Cerrar sesión" es un `<button>`: el subrayado no es decoración, es la afordancia —
  no se elimina en `prefers-reduced-motion` ni en hover. Contraste `verde-500` sobre
  `crema-100` = 3.9:1, válido a 15 px 800 (texto grande).
- Contraste de la etiqueta ADMIN: `amarillo-700` sobre `amarillo-100` = 6.1:1.
- El código se anuncia dígito a dígito: `aria-label="Código de la casa: 6 7 6 7 6 7 6 7"`.
- ✎ y ✓ llevan `aria-label` ("Editar el nombre de la casa" / "Guardar el nombre").
