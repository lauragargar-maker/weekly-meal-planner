# Vídeo promocional de ¡Ñam! (la app completa)

**Guion v1 · 4 nov 2026 · aprobado: vertical y horizontal, 55 s, música y textos (la voz en off se grabará después con ElevenLabs), gratis, URL plan-semanal-comidas.vercel.app.** Producido con las herramientas de `promo/` (ver `promo/README.md`).

**Vídeos con locución:** `docs/promo/nam-video-vertical-voz.mp4` (1080×1920) y `docs/promo/nam-video-horizontal-voz.mp4` (1920×1080).
**Sin locución, solo música:** `docs/promo/nam-video-vertical.mp4` y `docs/promo/nam-video-horizontal.mp4`. La música sola está en `docs/promo/nam-musica.m4a` y la voz sola en `docs/promo/nam-locucion.m4a`.

**Locución (21 nov 2026):** ElevenLabs, voz *Cristina – Premium Spanish Female* (español de España), modelo multilingüe v2, cuenta Creator. Las frases y sus tiempos están en `promo/video/nam-voz.json` y se generan con `promo/record/voz.py`. La música baja sola mientras se habla, y la mezcla está a -14 LUFS.

> **Cambios respecto al guion inicial, al grabar la app real:**
> - **Escena 4:** la semana siguiente no se genera con un botón: se crea sola al abrirla. Se enseña eso (toque en «›» y aparece la semana completa), con el texto *«Cada semana, el menú se hace solo»*.
> - **Escena 3:** en el paso 2 el pescado sube a 3, la legumbre a 2 y en *«En la cena, nada de…»* se añade *patata* (*pasta* ya viene marcada).
> - **Escena 5:** el plato nuevo del jueves es *Bacalao con tomate* (filtro *Pescado*), y luego el jueves se cambia por el viernes.
> - **Escena 8:** al tocar *Compartir* el código llega a un chat familiar: *«Únete a Casa García en ¡Ñam! con el código 482 193»*.

- **Objetivo:** explicar en menos de un minuto qué es ¡Ñam!, qué problema resuelve y por qué merece la pena, ahora que el registro está abierto a todo el mundo.
- **Duración:** 55 s (máximo 1 min). Hay una versión corta de 30 s al final.
- **Formatos:** vertical 9:16 (1080×1920) para Reels, Stories, TikTok y estados de WhatsApp, y horizontal 16:9 (1920×1080) para la web, YouTube o un email. Mismo montaje: en horizontal los textos van a la izquierda y el móvil a la derecha.
- **Pantallas:** grabaciones reales de la app en móvil (390×844), con el hogar de demo «Casa García» en memoria (`promo/app`), sin tocar dev ni producción.
- **Sonido:** música alegre y textos en pantalla, para que se entienda sin sonido. La voz en off de cada escena está escrita abajo, con sus tiempos, para grabarla con ElevenLabs.

**Propuesta de valor (la frase que tiene que quedar):**
> *La semana de comidas, decidida en un minuto y compartida con toda la casa.*

**Los tres beneficios que sostienen el vídeo:**
1. **Se acabó el «¿qué comemos hoy?».** Quitas la carga mental de decidir cada día.
2. **Un menú a vuestra medida.** Equilibrado, variado y con vuestras reglas y vuestros platos.
3. **Todo el hogar a una.** El mismo plan y la misma lista de la compra para toda la familia.

---

## Estructura

| # | Tiempo | Bloque | Pantalla real |
|---|---|---|---|
| 1 | 0–5 s | El problema (gancho) | — (gráfico) |
| 2 | 5–9 s | La promesa | Semana con el menú completo |
| 3 | 9–18 s | Vuestras reglas | Onboarding, pasos 1 y 2 |
| 4 | 18–25 s | La semana, generada | «›» → la semana siguiente se crea sola |
| 5 | 25–32 s | Cambiar es tocar el día | Editor del día + intercambiar días |
| 6 | 32–38 s | Vuestros platos | Nuestros platos + ficha con receta |
| 7 | 38–45 s | La lista de la compra | Selector de días → lista por secciones |
| 8 | 45–51 s | Toda la casa a una | Familia: código de la casa + dos móviles |
| 9 | 51–55 s | Cierre y llamada a la acción | Logo + semana |

---

## Escenas

### 1 · El problema (0–5 s)
- **Imagen:** fondo crema de la marca. Bocadillos de chat que entran rápido, uno encima de otro: *«¿Qué hay de comer?»*, *«¿Otra vez pasta?»*, *«¿Y para cenar?»*. Al tercero tiemblan y se borran de golpe.
- **Texto:** *«¿Qué comemos hoy?»* → *«Todos los días, la misma pregunta.»*
- **Voz** (1 s): «¿Qué comemos hoy? La pregunta de cada día.»

### 2 · La promesa (5–9 s)
- **Imagen:** entra el móvil con la pantalla **Semana**: la tarjeta de hoy destacada y los días con comida y cena. Scroll suave por la semana.
- **Texto:** **¡Ñam!** · *«Tu semana de comidas, decidida en un minuto.»*
- **Voz** (5.5 s): «Con Ñam, la semana queda decidida en un minuto.»

### 3 · Vuestras reglas (9–18 s)
- **Imagen 1 (9–13 s):** onboarding, **paso 1**: se toca *«Primero y segundo»* en la comida y *«Un plato»* en la cena.
- **Imagen 2 (13–18 s):** **paso 2**: el stepper de *«Pescado al menos…»* sube a 2, *«Legumbre al menos…»* a 2, y en *«En la cena, nada de…»* se marca el chip *pasta*.
- **Texto:** *«Dile cómo coméis en casa»* · *Primero y segundo, un plato en la cena…* → *«Más pescado, más legumbre…»* · *y lo que no queréis por la noche*
- **Voz** (9.3 s): «Le cuentas cómo coméis en casa: cuánto pescado, cuánta legumbre y qué no queréis por la noche.»

### 4 · La semana, generada (18–25 s)
- **Imagen 1 (18–20 s):** en la semana actual se toca **«›»** para ver la próxima semana, que todavía no tenía menú.
- **Imagen 2 (20–25 s):** la semana completa aparece sola. Zoom a los primeros días para que se lean los platos.
- **Texto:** *«Cada semana, el menú se hace solo»* → *«7 días de comidas y cenas»* · *variados, equilibrados y con vuestras reglas*
- **Voz** (18.2 s): «Y cada semana, el menú se hace solo: siete días variados y con vuestras reglas.»

### 5 · Cambiar es tocar el día (25–32 s)
- **Imagen 1 (25–29 s):** toque en el **jueves** → se abre el editor del día → toque en el segundo de la cena → se elige otro plato en el selector.
- **Imagen 2 (29–32 s):** **«⇄ Intercambiar con otro día»** → se elige el viernes y los dos días se cambian.
- **Texto:** *«¿Hoy no apetece?»* · *Toca el día y cámbialo* → *«O pásalo a otro día»*
- **Voz** (25.2 s): «¿Hoy no apetece? Toca el día y cámbialo… o pásalo a otro día.»

### 6 · Vuestros platos (32–38 s)
- **Imagen 1 (32–35 s):** pantalla **Nuestros platos**: scroll por el catálogo y se toca el filtro *«Únicos»*.
- **Imagen 2 (35–38 s):** se abre la ficha de *Tortilla de la abuela* (plato propio), con sus ingredientes y el enlace a la receta.
- **Texto:** *«Más de 60 platos de los de casa»* · *para empezar desde el primer día* → *«Y los vuestros, con su receta»*
- **Voz** (32.1 s): «Empiezas con más de sesenta platos de casa y añades los vuestros, con su receta.»

> El catálogo sugerido tiene 65 platos, así que «más de 60» es cierto.

### 7 · La lista de la compra (38–45 s)
- **Imagen 1 (38–41 s):** botón 🛒 **Lista de la compra** → selector de días ya marcado → **«Generar lista»**.
- **Imagen 2 (41–45 s):** la lista **agrupada por secciones del súper**, con el plato de origen bajo cada artículo; se marcan dos artículos.
- **Texto:** *«La lista de la compra se hace sola»* → *«Ordenada por pasillos del súper»* · *y con el plato del que sale cada cosa*
- **Voz** (38.2 s): «Y la lista de la compra se hace sola, ordenada por pasillos del súper.»

### 8 · Toda la casa a una (45–51 s)
- **Imagen 1 (45–48 s):** pantalla **Familia**: el código de la casa grande, toque en **Compartir**.
- **Imagen 2 (48–51 s):** dos móviles del mismo hogar lado a lado: en uno se tacha *Tomates* en la lista y en el otro se tacha a la vez.
- **Texto:** *«Comparte el código con tu familia»* → *«Todos con el mismo menú y la misma lista»*
- **Voz** (45.2 s): «Comparte el código de tu casa, y todos veréis el mismo menú y la misma lista.»

### 9 · Cierre (51–55 s)
- **Imagen:** logo de ¡Ñam! y el móvil con la semana completa.
- **Texto:** *«¡Ñam! · Deja de pensar qué comer. Empieza a disfrutarlo.»* · botón *«Pruébalo gratis»* · *plan-semanal-comidas.vercel.app* · *«Entra con tu correo, sin contraseñas»*
- **Voz** (51.6 s): «Deja de pensar qué comer. Prueba Ñam, gratis.»

---

## Versión corta de 30 s
Escenas 1 (0–3), 2 (3–6), 4 (6–12), 5 solo con el editor del día (12–17), 7 (17–23), 8 solo con los dos móviles (23–27) y 9 (27–30). Se quitan las reglas y el catálogo.

## Cuidado con lo que prometemos
- **No hay cantidades** en la lista de la compra: no mostrar ni decir «500 g».
- **No hay recetas dentro de la app:** cada plato enlaza a una receta externa (o a la vuestra).
- **No hay roles** (todos los miembros del hogar son iguales) ni lista de miembros: no se enseña «quién está en casa».
- **Las notificaciones por WhatsApp no están activas** (el cron está pausado): no se prometen. Compartir la lista por WhatsApp como texto sí existe.
- **Sin conexión no funciona.**
- **«Gratis» y la URL:** confirmados (4 nov 2026).

## Cómo se ha producido
1. El hogar de demo de `promo/app` (en memoria, sin tocar dev ni producción), con un modo `?onboarding` para los pasos de las reglas.
2. Cada escena grabada con `promo/record/record-nam.mjs` (Playwright, 390×844 a 3x).
3. Montaje en el compositor HTML `promo/video/nam.html` (textos, marco de móvil, zooms y dedo), renderizado a MP4 a 30 fps en los dos formatos.
4. Música generada con `promo/record/music.py` (sin problemas de licencia).
