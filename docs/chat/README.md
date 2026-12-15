# Historial de cambios (chat con Claude)

- Animaciones: `src/components/jp/AnimacionesJP.tsx` (contexto, pausa, luces) + `MovimientoIntenso.tsx` (entrada lateral ligada al scroll, rebote, onda al click, imán en botones, barra de progreso).
- Diseño final unido: portada con foto, biografía sticky (`Portada.tsx`), firma `FirmaJP`, marquesinas, `ChispasClick`, `inicio-arriba` y `styles.css` (ver `docs/CAMBIOS.md`).
- `Efectos.tsx` del ZIP final se reemplazó por AnimacionesJP + MovimientoIntenso (ambos escribían `transform` y se pisaban).
- Cambio menor: `Portada.tsx` usa `dataset["estatico"]` para pasar `tsc`.
- Lovable: el motor decorativo vive en AnimacionesJP; se respeta pausa y movimiento reducido.
