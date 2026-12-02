# Spec — CatalogChecklist

Archivo: `src/components/CatalogChecklist.tsx`

## Layout
- `.card max-w-sm mx-auto text-left`, `p-4`.
- Título `.label-nam`: "PARA UN MENÚ COMPLETO NECESITÁIS".
- Lista `flex flex-col gap-2.5`, `mt-2`.

## Fila de requisito
- `flex items-center gap-3`, alto mínimo 32 px.
- Indicador 24 px `rounded-full`:
  - cumplido → `bg-verde-500` con ✓ blanco 12 px 800;
  - pendiente → `bg-crema-200 border-2 border-crema-300`, sin glifo.
  `aria-hidden="true"` (el estado va en el texto).
- Etiqueta `flex-1` 14 px 700 Nunito Sans: cumplido `tinta-300`, pendiente `tinta-900`.
- Contador "{have}/{need}" 14 px 800 `tinta-500` a la derecha.
- Opcional: barra de progreso 6 px `rounded-full bg-crema-200` bajo la etiqueta,
  relleno `bg-verde-500` al `min(have/need,1)`.

## Anatomía
```jsx
<div className="card max-w-sm mx-auto text-left">
  <p className="label-nam">Para un menú completo necesitáis</p>
  <ul className="mt-2 flex flex-col gap-2.5">
    {requirements.map(req => (
      <li key={req.label} className="flex items-center gap-3">
        <span aria-hidden className={"h-6 w-6 flex-none rounded-full grid place-items-center text-xs font-extrabold " +
          (req.met ? "bg-verde-500 text-white" : "bg-crema-200 border-2 border-crema-300 text-transparent")}>✓</span>
        <span className={"flex-1 text-sm font-bold font-sans " + (req.met ? "text-tinta-300" : "text-tinta-900")}>{req.label}</span>
        <span className="text-sm font-extrabold text-tinta-500">{req.have}/{req.need}</span>
      </li>
    ))}
  </ul>
</div>
```

## Estados
| Estado | Tratamiento |
|---|---|
| Todo cumplido | todas las filas en `tinta-300` + nota 13 px 800 `verde-700` "¡Listo para generar la semana!" |
| Nada cumplido | filas en `tinta-900`, contadores `0/n` |
| Vacío / cargando | no aplica: se calcula en cliente desde `dishIdeas` |
