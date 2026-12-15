# Simplificación del formulario de contratación

## Cambio solicitado
Se eliminó por completo la sección D, «Información adicional», del formulario de JP WISLEYS.

## Elementos retirados
- Selector «Cantidad aproximada de asistentes».
- Campo «Observaciones especiales».
- Tarjeta completa correspondiente a la sección D.

## Alcance funcional
- Los campos ya no se solicitan en el formulario.
- No se incluyen en los nuevos contratos descargables.
- No se incluyen en los mensajes de WhatsApp generados para nuevas solicitudes.
- El servidor ya no inserta esos valores en nuevas solicitudes.
- La política de tratamiento de datos se actualizó para describir los datos que actualmente se recopilan.

## Compatibilidad con registros anteriores
Los campos históricos se mantienen disponibles en el panel administrativo. No se borraron columnas ni datos de la base de datos.

## Validación
Se revisaron las referencias del formulario y del flujo de nuevas solicitudes. No se pudo ejecutar build, lint ni Vitest porque el ZIP no incluye `node_modules`.
