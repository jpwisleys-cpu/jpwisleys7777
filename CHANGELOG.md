# Changelog

## [Unreleased] - 2026-12-15

### Added (módulo de administrador unificado)
- Nueva ruta `/admin` (no indexada): Resumen, Analítica, Propuestas, Mensajes, Clientes y Avisos, con informes CSV e impresión/PDF.
- Rastreo anónimo de visitas y clics (WhatsApp, Contratar, redes), con origen por red/UTM; sin IP y respetando «No rastrear».
- Cada mensaje o propuesta nueva guarda su origen y genera un aviso en el panel.
- Política de datos actualizada con la medición anónima.
- `docs/admin-migracion.sql` (tablas `site_visits`, `site_events`, `admin_notifications`, columnas de estado/notas/origen) y `docs/ADMIN-LEEME.md`.

### Changed (unificación)
- Se conservan el formulario simplificado (WhatsApp), la idempotencia, el presupuesto por tarifa y el aviso por WhatsApp; el paquete de admin se adaptó a ellos (los mensajes se muestran con WhatsApp en vez de correo, y no se envía correo).
- Las funciones del panel de llave maestra pasaron a `admin-clave.functions.ts`; `admin.functions.ts` es ahora el del dashboard `/admin`.
- Los estados de la base de datos se amplían (la migración reemplaza las restricciones CHECK existentes).

### Changed
- Rediseñada exclusivamente la sección «Creemos una experiencia» como captación minimalista de leads.
- El formulario ahora solicita únicamente nombre, código de país, número de WhatsApp y autorización de tratamiento de datos.
- Añadido selector internacional de prefijo, con Colombia (+57) predeterminado y opción para introducir otro código.
- Incorporado panel Liquid Glass desplegable, confirmación de envío y validación accesible.
- Integrada la notificación administrativa por WhatsApp y la consulta de contactos desde el panel privado existente.
- Añadida clave de idempotencia para evitar duplicados por doble clic o reintentos de la misma solicitud.

### Database
- Nueva migración `20261215100000_contact_lead_generation.sql`: añade clave de idempotencia única, permite el campo de correo legado vacío y establece valor predeterminado para el mensaje legado.
- Se reutiliza `contact_submissions`; no se crea una tabla paralela.

### Validation
- Actualizados los tests de validación y notificación de leads.
- Build, lint y pruebas deben ejecutarse después de instalar dependencias y aplicar la migración en el proyecto Supabase.


## [Unreleased] - 2026-12-15

### Changed
- Eliminada por completo la sección D «Información adicional» del formulario de contratación.
- Retirados del formulario los campos «Cantidad aproximada de asistentes» y «Observaciones especiales».
- Los nuevos contratos descargables y mensajes de WhatsApp ya no incluyen esos campos.
- La función de registro deja de enviar esos datos en nuevas solicitudes.
- Actualizada la política de tratamiento de datos para reflejar los datos que solicita actualmente el formulario.

### Compatibility
- Se conservan en el panel administrativo los campos históricos de asistentes y observaciones para poder consultar solicitudes antiguas.
- No se eliminan columnas ni registros de la base de datos.

### Validation
- Revisados los componentes y referencias del formulario para confirmar que la sección D ya no se renderiza.
- Build, lint y pruebas automatizadas pendientes de ejecución en un entorno con dependencias instaladas.

## [Unreleased]

### Changed

- Sección «Redes oficiales» rediseñada como carrusel horizontal infinito (`RedesCarrusel.tsx`): arrastre táctil y con mouse, flechas laterales, desplazamiento automático opcional y pausable, tarjetas Liquid Glass con luz y profundidad. Mismos enlaces y usuarios de `datos-jp.ts`.

### Added

- Las solicitudes de contratación y de contacto llegan al WhatsApp de JP: envío automático desde el servidor (CallMeBot o WhatsApp Cloud API, según secretos) y botón de respaldo para el cliente. Ver `docs/CAMBIOS.md`.
- Administrador en la misma página (enlace en el pie o `#admin`) protegido con llave maestra (`JP_MASTER_KEY`): lista, filtra, cambia estado, escribe al cliente, reenvía a WhatsApp y elimina.
- Migración `20261215090000_admin_and_whatsapp.sql` (estado, aviso enviado, presupuesto, WhatsApp de contacto).
- Pruebas del presupuesto, validación, mensajes, envío a WhatsApp y acceso del administrador (29 en total).

### Removed

- Todo el uso de correo: campo en ambos formularios, botón `mailto`, aviso por email y referencias en la política de datos.
- Descarga automática del `.txt` al enviar la solicitud.

### Changed

- Presupuesto calculado también en el servidor; duraciones de 5 y 6 horas; "Más de 6 horas" se cotiza con JP.
- Formulario de contratación con campo trampa anti-bots y validación de tipo y duración.
- `public/` de 13 MB a 1,5 MB (originales en `originales/`).
- Formato Prettier aplicado y error de lint corregido.

### Fixed

- Desajuste de hidratación en `AnimacionesJP`.

### Added

- Se incorporó un presupuesto estimado destacado, de ancho completo, con tipografía de mayor tamaño y un indicador circular verde de vidrio esmerilado con el símbolo `$` en blanco.
- Se muestra de forma dinámica el valor del anticipo equivalente al 50% del presupuesto estimado, junto con una explicación de su cálculo.
- Se añadió un mensaje de confirmación personalizado que incorpora el nombre y el número de WhatsApp introducidos por el cliente.
- Se integró la firma gráfica original de JP WISLEYS en formato WebP transparente en `public/firma-jp-wisleys.webp`.

### Changed

- Se reorganizó el selector de tipo de evento para agrupar en una sola opción visual las categorías que comparten tarifa:
  - **Discoteca / Bar:** $200.000 COP.
  - **Evento privado / Cumpleaños:** $150.000 COP.
  - **Evento empresarial / Comunitario:** $300.000 COP.
  - **Cundinamarca:** $450.000 COP.
  - **Nacional:** $600.000 COP.
  - **Festival:** por propuesta.
- Se mantiene la identificación de la categoría elegida para el registro de la solicitud y la cotización.
- Se ajustó el diseño responsive de los selectores del formulario de contratación para evitar que las opciones y sus precios se desborden de las tarjetas en pantallas móviles.
- Se permite que los selectores se distribuyan en varias filas en espacios estrechos y que los textos largos se ajusten al ancho disponible.
- Se conserva el desplazamiento horizontal de los pasos de contratación como alternativa compacta en móvil.
- Se ajustaron los textos largos del presupuesto estimado y del aviso de confirmación para mejorar su lectura en pantallas pequeñas.

### Pricing

- Se establece la tarifa **Nacional** en **$600.000 COP**.
- La tarifa nacional contempla transporte, alojamiento y viáticos adicionales, según corresponda.
- La tarifa de **Festival** continúa cotizándose por propuesta.

### Validation

- La revisión visual descrita se basa en las capturas móviles compartidas durante el desarrollo.
- Build de producción, lint, pruebas automatizadas y validación en dispositivos físicos: **pendientes**. No considerar esta versión validada para producción hasta completar esas comprobaciones.

## Historial anterior

Los cambios anteriores de rendimiento móvil, animaciones y experiencia de contratación se documentan en `docs/CAMBIOS.md`.


## Rediseño de billetes 2027 — retratos ilustrados
- Se reemplazó el retrato fotográfico de JP por retratos vectoriales ilustrados de Pablo Escobar y Tony Montana en medallones alternados.
- Se retiró el logotipo de JP WISLEYS de los cinco billetes; se conserva únicamente la firma artística como identificador gráfico del artista.
- Se actualizó la paleta de los billetes a verde dólar, verde oliva, verde salvia y papel marfil, con guilloché, rosetas, seriales y cintas de seguridad decorativas.
- Se añadieron pequeños stickers originales de magnate, moneda y bolsa de dinero, inspirados en el imaginario de Monopoly/Tío Rico sin reproducir logotipos ni personajes registrados.
- Se reforzó la jerarquía visual del tipo de evento y del valor de contratación.
- Las dos tarjetas Black Gold, el formulario de contratación y las condiciones comerciales permanecen separados y conservan su funcionamiento.
- Los billetes incluyen la leyenda de pieza de colección no monetaria.

## Rider técnico 2027 — acordeón y fotografía real
- Se reorganizó exclusivamente la sección Rider técnico: resumen compacto inicial y especificaciones dentro de un único acordeón cerrado por defecto.
- Se añadieron transiciones Liquid Glass, indicador de flecha, comportamiento móvil y soporte para movimiento reducido.
- Se sustituyeron las ilustraciones vectoriales del rider visible por fotografías de producto reales para cada modelo mostrado y fotografías de referencia para cabina, monitores, bajos, computador y visuales.
- Se conservaron los modelos y las categorías. Se corrigieron las denominaciones `DDJ-XZ` y `DDJ-AZ` a `XDJ-XZ` y `XDJ-AZ`, que son los nombres de producto publicados por Pioneer DJ/AlphaTheta.
- Se mantuvieron la lista de verificación, descarga del rider y contacto por WhatsApp.
