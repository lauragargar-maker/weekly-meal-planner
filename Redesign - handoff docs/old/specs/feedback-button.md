# Spec — Botón de feedback y su hoja (encargo 4)

Archivos: cabecera de la app (`src/App.tsx`) + nuevo `src/components/FeedbackSheet.tsx`
Capturas: `feedback-mobile-01-boton.png`, `feedback-mobile-02-hoja.png`
Referencia viva: `Home Propuestas.dc.html`, turno 3 (ids `3m`, `3r`, `3s`).
Icono: `assets/icon-feedback.svg`

> Este flujo **no está en el prototipo clicable**. La referencia son las capturas y este documento.

## Decisión

El feedback vive **en la cabecera**, no en un botón flotante. Un botón flotante inferior chocaba con
la barra de navegación y con el contenido; en la cabecera no solapa nada y viaja con la app en las
tres pantallas.

**Descartadas:** botón flotante inferior (solape) y pestaña lateral que se expande
(`3m` opción B: más visible, pero tapa contenido).

---

## §1 El botón

Captura: `feedback-mobile-01-boton.png`

Va en la cabecera, **último elemento a la derecha**, después del nombre de la casa.

- Círculo **44 × 44 px**, `bg-white`, borde 2 px `tinta-900`, `rounded-full`,
  sombra dura `3px 3px 0 crema-200`.
- Dentro, el icono **bocadillo con tres puntos** a 23 px, `stroke-[2.4] text-tinta-900`
  (`assets/icon-feedback.svg`, hereda `currentColor`).
- Al pulsar: `translate-y-[2px]` y sombra a 0 — el patrón general de botones de ¡Ñam!.
- `aria-label="Contarnos qué tal"`. Sin etiqueta de texto visible.
- En escritorio, mismo sitio y mismo tamaño; la cabecera ya lleva las pestañas a la izquierda
  (ver `specs/navigation.md`).

**Elección de icono.** Se probaron tres (`3r`): cara sonriente (se confunde con "mi perfil", que es
justo lo que suele haber en esa esquina), nota con lápiz (el lápiz ya significa "editar" en la app)
y bocadillo con puntos, **el elegido**: es el único que no colisiona con otro significado del sistema.
Existe una variante en círculo `amarillo-500` si en la beta se ve que nadie lo encuentra; empezamos
con la blanca, que no compite con el logotipo.

> Se maquetó también un bocadillo **con estrella** (rating). Queda **fuera** mientras la hoja no
> pida una valoración: prometería estrellas que no hay. Si algún día se añade puntuación,
> ese icono es el candidato.

**No aparece** en: pantalla de acceso ni durante el onboarding. Sólo dentro de la app
(Semana, Platos, Familia).

---

## §2 Al pulsarlo: la hoja

Captura: `feedback-mobile-02-hoja.png`

Bottom sheet **a la altura del contenido** (no pantalla completa): esto se contesta en 20 segundos.
Móvil: pegada abajo, `rounded-t-[28px]`, borde superior 3 px `tinta-900`, `bg-crema-100`,
`px-5 pt-3 pb-6`, asa de 44 × 5 px `crema-300` centrada.
Escritorio (≥768 px): mismo contenido en modal centrado de 460 px, `rounded-sheet`, borde 3 px.

Scrim `rgba(38,33,28,0.42)`. El contenido de detrás no se desplaza (`overflow:hidden` en `body`).

Contenido, en orden:

1. **H2** 23 px 800: "¿Nos cuentas qué tal?" + subtítulo 14 px 700 Nunito Sans `tinta-500`:
   "Estamos en beta y leemos todo lo que llega."
2. **Cerrar**: círculo 44 px `bg-white` borde 2 px `crema-300`, glifo ✕, arriba a la derecha.
   `aria-label="Cerrar"`.
3. **Tipo (opcional)**: tres chips en una fila, `role="radiogroup" aria-label="Tipo de comentario"`,
   valores `bug | idea | otro` → "Algo falla" · "Una idea" · "Otra cosa".
   Sin preselección. Chip apagado: `bg-white` borde 2 px `crema-300` texto `tinta-500`.
   Chip encendido: `bg-amarillo-500` borde 2 px `tinta-900` texto `tinta-900`.
   Se puede deseleccionar volviéndolo a tocar.
4. **Texto (obligatorio)**: `<textarea>` `min-h-[104px]`, borde 3 px `tinta-900`, radio 20 px,
   sombra dura 5 px, 16 px 700, placeholder "Cuéntanoslo con tus palabras…".
   **16 px como mínimo** para que iOS no haga zoom al enfocar. Autofoco al abrir en escritorio; en
   móvil **no** (el teclado taparía la hoja antes de que se lea el título).
5. **CTA** `.btn-primary w-full` "Enviar". Deshabilitado (`bg-crema-400 text-crema-100`) mientras
   el texto tenga menos de **4 caracteres** sin contar espacios.
6. **Nota** 12,5 px 700 `tinta-500` centrada: "Enviamos también en qué pantalla estabas y la versión
   de la app. Nada más." — no es letra pequeña legal, es la promesa de qué se manda.

### Qué se envía

```ts
{ type: 'bug' | 'idea' | 'otro' | null,
  message: string,          // recortado, máx. 1000 caracteres
  screen: 'semana' | 'platos' | 'familia',
  app_version: string,
  household_id: string,
  user_id: string }
```

Sin capturas de pantalla, sin datos del plan, sin nada que el usuario no vea en la nota.

### Estados

| Estado | Qué se ve |
|---|---|
| Enviando | CTA con texto "Enviando…" y `aria-busy`; chips y textarea deshabilitados |
| Enviado | La hoja **no se cierra sola**: sustituye su contenido por el acuse (§3) |
| Error de red | `.error-nam` sobre el CTA: "No hemos podido enviarlo. Inténtalo en un momento." El texto escrito **no se pierde** |

### Acuse de recibo

Círculo de 56 px `verde-500` borde 3 px `tinta-900` con ✓ blanco · "¡Gracias!" 21 px 800 ·
"Lo leeremos esta semana. Si hace falta, te escribimos al correo." 14 px 700 ·
botón secundario "Cerrar" (borde 3 px `tinta-900`, sombra dura 4 px).
Se anuncia con `role="status" aria-live="polite"`.

---

## §3 Comportamiento

- Se cierra con: ✕, el botón "Cerrar" del acuse, `Escape`, tocar el scrim, o arrastrando la hoja
  hacia abajo (móvil).
- Al cerrar sin enviar, el texto escrito **se descarta** (sin diálogo de confirmación: es un campo
  corto). Si en la beta se ve que se pierde texto, se revisa.
- Foco atrapado dentro de la hoja mientras está abierta; al cerrar vuelve al botón de la cabecera.
- La barra de navegación inferior queda **bajo el scrim** y no es navegable mientras la hoja está
  abierta (mismo patrón que las demás hojas, ver `specs/navigation.md` §3).
- Envío limitado a **uno cada 10 segundos** por usuario, para no castigar el doble toque.

## Accesibilidad

`role="dialog" aria-modal="true" aria-labelledby` apuntando al H2.
Contrastes: chip encendido amarillo/tinta 9,8:1 · texto de la nota `tinta-500` sobre crema 5,4:1 ·
CTA blanco sobre `verde-500` 4,6:1 (texto 17 px 800, AA grande).
Todas las áreas táctiles ≥ 44 px.
