# Changelog visual — antes → después

Solo capa visual. Ningún cambio de lógica, estado, props, Supabase ni flujo de datos.

## Global
| Antes | Después |
|---|---|
| Escala `primary` azul (`#0ea5e9`…) | Eliminada. Nueva paleta `verde` / `crema` / `tinta` / `amarillo` / `rojo` |
| `bg-gray-50` + `text-gray-900` en `body` | `bg-crema-100` + `text-tinta-900` + `font-display` |
| Sans del sistema | Baloo 2 (UI) + Nunito Sans (texto) |
| `.btn-primary` azul `rounded-lg px-4 py-2` | Píldora verde, `px-6 py-3.5`, alto mín. 48 px |
| `.btn-secondary` `bg-gray-200` | Blanco con borde 2 px `crema-300` |
| `.card` `rounded-lg shadow-md p-6` | `rounded-card` 22 px, borde 2 px, sin sombra difusa |
| Sin clases de chip/input/label | `.chip`, `.chip-on`, `.input-nam`, `.input-hero`, `.label-nam`, `.help-nam`, `.error-nam`, `.btn-dark`, `.btn-danger`, `.card-hoy`, `.card-edit` |
| Sombras difusas (`shadow-md/xl`) | Sombra dura desplazada `6px 6px 0 #f0e2c8` |
| Sin estados de vacío/error/carga diseñados | Los tres definidos para agenda y catálogo |

## LoginScreen
| Antes | Después |
|---|---|
| Tarjeta blanca sobre gris | Fondo verde a sangre, sin tarjeta |
| H1 "Menú Semanal" 24 px bold | Logotipo "¡Ñam!" 54/72 px amarillo rotado −3° con sombra dura de texto |
| Input gris `rounded-lg` | Píldora blanca |
| CTA azul | CTA `.btn-dark` |
| Estado "enviado" en texto plano | Círculo amarillo de 96 px + título 26 px + botón secundario |

## OnboardingScreen
| Antes | Después |
|---|---|
| Tarjeta `max-w-md` centrada | Pantalla completa crema, contenido `max-w-md` |
| Tabs con `bg-primary-600` / borde gris | Chips píldora, activo verde |
| Inputs `rounded-lg` borde gris | `.input-hero`: borde 3 px tinta, radio 20 px, sombra dura |
| Checkbox "catálogo sugerido" | Tarjeta seleccionable con badge "RECOMENDADO" amarillo |
| Sin indicación de progreso | Barra de 3 segmentos + "PASO N DE 3" en rojo |
| Labels `text-sm font-medium` gris | Mayúsculas 13 px 800 con `tracking` |

## OnboardingScreen — v2 (encargo 1, ronda 2)
Sustituye a la tabla anterior de OnboardingScreen. Spec: `specs/onboarding-v2.md`.

| Antes | Después |
|---|---|
| "3 pasos" que en realidad pedían más cosas | Sólo la configuración de la casa va numerada; bifurcación, crear y unirse no llevan número |
| Tabs Crear/Unirme dentro del formulario | Pantalla de bifurcación con dos tarjetas que declaran su coste ("2 minutos" / "un código"), sin preselección |
| Código de la beta en ningún sitio | Campo propio en "Crear un hogar", validado **antes** de invertir tiempo en reglas y platos |
| Sin preguntar la estructura de las comidas | Paso 1: plato único / primero y segundo / **indistinto** (recomendado) + cena de uno o dos platos, con ejemplos reales |
| Todas las reglas siempre visibles | Paso 2: la regla "verdura en todas las cenas" **sólo existe** si la cena es de dos platos (no se pinta deshabilitada) |
| Reglas como casillas + stepper de 24 px | Tarjeta única de filas con divisores; stepper de botones circulares de 44 px, rango 1–7, límite atenuado |
| Selector "la semana empieza en…" | Retirado: la semana es lunes → domingo |
| Tarjeta "usar los platos de siempre" / "elegirlos yo" | Paso 3: catálogo propuesto y se descarta tocando la fila |
| Contador "X de 20 mínimos" en píldora | Línea de texto bajo la lista: "44 de 50 platos" |
| Filtros con la cuenta dentro del chip, en carrusel | Lista fija de ingredientes (Todos, Verdura, Carne, Pescado, Pasta, Arroz, Legumbre), chips al tamaño de Platos, envolviendo en dos filas, sin cifras |
| Sin salida cuando las reglas no cuadran | Indicador amarillo con lo que falta + enlace "Cambiar reglas" (siempre disponible) + fila "Añadir un plato mío" al final de la lista |
| "Añadir plato" en el pie | Última fila de la lista, con borde discontinuo, presente con cualquier filtro |
| Etiqueta de plato "Pescado · comida y cena" | Sólo el ingrediente |
| CTA secundario con borde fino de 2 px | Contorno tinta de 3 px + sombra dura de 4 px, 56 px de alto: se lee como botón sin robar foco |
| Código familiar de 8 dígitos como texto | Seis casillas de 44×60 px, `autoComplete="one-time-code"` |

## AuthGate
| Antes | Después |
|---|---|
| Spinner 48 px `border-b-2` azul | Anillo 56 px crema con tope verde |
| "Cargando…" | "Montando vuestra semana…" |
| Tarjeta de error neutra | `.card` con borde 3 px rojo, icono circular en `rojo-100`, `role="alert"` |

## MenuAgendaView
| Antes | Después |
|---|---|
| Todo dentro de una `.card` blanca con sombra | Sin envoltorio; el fondo crema de la página hace de lienzo |
| Días en `bg-gray-50` con borde gris | Tarjetas blancas, borde 2 px crema, radio 22 px |
| El día de hoy no se distingue | Semana actual en escritorio: tarjeta de hoy de 340 px a la izquierda + rejilla 3×2 con los otros 6 días; borde 3 px negro, sombra dura y badge "HOY" superpuesto (fuera del flujo, no desplaza el contenido) |
| Mismo layout 4+3 para cualquier semana | El 4+3 uniforme se reserva para la **próxima semana**, donde no hay "hoy" que destacar |
| Días pasados iguales al resto | `opacity-[0.55–0.62]` |
| `border-l-4 border-primary-500` + 🌅 / 🌙 | Círculo de color con ☀ / ☾ + etiqueta "COMIDA"/"CENA" en 11–12 px mayúsculas |
| Móvil: mismas tarjetas grandes | Hoy grande, resto en fila compacta con chip de fecha |
| Flechas circulares grises | Cuadrados 36/44 px `rounded-xl` con borde 2 px |
| "Semana actual" 14 px azul | Etiqueta 12–13 px 800 verde con `tracking` |
| Edición por plato al hacer hover | Modo edición de **toda la semana**: banner oscuro + tarjetas de borde discontinuo + filas tocables |
| Sin distinción de rol | Miembro ve "Solo el admin puede editar el plan." |

## DishEditor
| Antes | Después |
|---|---|
| `<select>` nativo con borde azul | Bottom sheet (móvil) / popover (escritorio) con buscador y filtros |
| Lápiz visible solo en hover (inaccesible en táctil) | Fila entera tocable con ✎ permanente en modo edición |
| "+ Añadir plato nuevo…" como `<option>` | Botón con borde discontinuo verde al pie del sheet |

## Editar tocando el día (encargo 2, ronda 2)
Sustituye a las filas de edición de MenuAgendaView y DishEditor. Spec: `specs/edit-day.md`.

| Antes | Después |
|---|---|
| Lápiz por comida en la tarjeta de hoy, botón de día en los demás | Un único lápiz de 44 px, centrado en el lado derecho de la tarjeta, igual en todos los días |
| Lápiz visible sólo al hacer hover | Permanente, y toda la tarjeta del día es tocable |
| Cabecera de hoy alta y vacía por el lápiz en su propia fila | El lápiz comparte fila con las comidas: tarjeta más corta |
| "↻ Cambiar el día entero" regeneraba comida y cena | Retirado: nada se regenera solo, se elige plato a plato |
| El número de platos lo fijaba sólo la regla de la casa | Control en la cabecera de cada comida: `＋ Primer plato` / `− Quitar el primero`, sólo para ese día |
| Añadir un primero dejaba un hueco "Elige el primero" y un aviso "Falta el primero" | Añadir abre la selección en el acto; si se cancela, el día se queda igual (sin huecos ni avisos) |
| Selección con filtro "Va bien aquí" y orden recomendado | Sólo filtros de ingrediente (Todos, Verdura, Carne, Pescado, Pasta, Arroz, Legumbre) |
| Las reglas de la casa bloqueaban o pedían confirmación | Nota ámbar en la línea del plato; el plato sigue siendo elegible |
| Hoja del día y hoja de plato apiladas (dos scrims, dos asas, dos ✕) | Móvil: **una sola hoja de dos pasos**, la selección entra deslizando y ‹ vuelve al día |
| En escritorio, el mismo patrón modal que en móvil | Escritorio: **panel lateral de 430 px sin scrim**, la semana pasa a rejilla de 2 columnas, el día abierto lleva "EDITANDO" y se cierra con "✓ Listo" |

## AddDishModal
| Antes | Después |
|---|---|
| Modal centrado 448 px también en móvil | Móvil a pantalla completa; escritorio 560 px crema `rounded-sheet` |
| Cuatro `<select>` nativos | Cuatro grupos de chips (radiogroup) |
| Radios "Solo esta vez / Guardar" | Tarjetas seleccionables con punto verde |
| Botones "Cancelar" + "Confirmar" azul | ✕ circular + `.btn-dark` "Guardar plato" |
| Sin borrado | "Borrar este plato" en rojo → modal de confirmación (`role="alertdialog"`, sin deshacer) |

## CatalogChecklist
| Antes | Después |
|---|---|
| ✅ / ⬜ como emoji de texto | Círculo 24 px verde con ✓ / crema con borde |
| Lista suelta | Dentro de `.card`, contador a la derecha y barra de progreso opcional |

## Familia (App.tsx)
| Antes | Después |
|---|---|
| Código de la casa como texto suelto en la cabecera | Tarjeta amarilla `amarillo-500` con el código a 32/40 px y botón "Compartir" oscuro |
| Miembros en lista plana | Filas con avatar circular de inicial (3 parejas de color fijas) |
| Rol de admin sin marcar | Etiqueta "ADMIN" ámbar tenue, rectangular (6 px): distintivo, no control — las píldoras quedan solo para acciones |
| "Cerrar sesión" en gris, sin afordancia | Enlace verde subrayado (patrón del onboarding), target de 44 px |
| Nombre de la casa no editable en sitio | ✎ junto al título → input en línea con ✓ (solo admin) |
| Ajustes sin distinción de rol | Miembro los ve atenuados con "Solo el admin puede cambiar los ajustes de la casa." |
| Sin layout de escritorio | `grid-cols-2`: código a la izquierda, miembros a la derecha |

## Catálogo de platos (App.tsx)
| Antes | Después |
|---|---|
| Lista simple | Buscador píldora + chips de filtro; escritorio en `grid-cols-3` |
| Sin diferencias por rol | Miembro sin ✎ ni "+", con aviso verde y "Sugerir un plato" |

## Navegación (encargo 3)
| Antes | Después |
|---|---|
| Navegación repartida entre el logotipo y la cabecera | Tres destinos fijos: Semana · Platos · Familia |
| En móvil había que subir arriba para cambiar de sección | Barra inferior fija de 60 px + safe-area, activo en amarillo-100 / rojo-600 |
| Escritorio sin estado activo claro | Pestañas en la cabecera con subrayado rojo de 3 px |
| El logotipo navegaba | El logotipo es sólo marca |

## Feedback (encargo 4)
| Antes | Después |
|---|---|
| Botón flotante inferior (solapaba con el contenido y con "Editar la semana") | Círculo de 44 px en la cabecera, con icono de bocadillo |
| Sin hoja de feedback | Hoja baja: tipo opcional (3 chips), texto obligatorio, CTA "Enviar", nota de qué se envía |
| — | Acuse de recibo dentro de la misma hoja, sin cierre automático |
