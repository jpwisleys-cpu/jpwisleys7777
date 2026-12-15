# Módulo de administrador · JP WISLEYS

Ruta: **/admin** (acceso por enlace mágico al correo; no indexada por buscadores).
Además sigue existiendo el panel antiguo dentro de la página (enlace del pie o `#admin`, con la llave maestra `JP_MASTER_KEY`): conserva «Reenviar a WhatsApp» y «Eliminar».

## Puesta en marcha (3 pasos)
1. **Base de datos** — pídele a Lovable: *"Aplica la migración de `docs/admin-migracion.sql`"* (AGENTS.md indica que la BD la gestiona Lovable). Crea `site_visits`, `site_events`, `admin_notifications`, agrega estado/notas/origen a mensajes y propuestas y **amplía los estados permitidos** (reemplaza las restricciones CHECK que ya existían).
2. **Secreto** — en Lovable → Secrets crea `ADMIN_EMAILS` con tu correo (varios separados por coma).
3. **Entrar** — abre `/admin`, escribe ese correo y abre el enlace que te llega.

Los formularios de contacto y contratación siguen funcionando aunque la migración no se haya aplicado (guardan sin origen).

## Qué incluye
- **Resumen**: visitas, visitantes únicos, posibles clientes, conversión, clics WhatsApp/Contratar, tendencia diaria, fuentes, embudo y rendimiento por fuente.
- **Analítica**: redes y sitios que redirigen, campañas UTM, dispositivos, navegadores, países, ciudades, horas y días pico, páginas, acciones de interés, propuestas por estado/tipo/ciudad. Botón Imprimir / PDF.
- **Propuestas**: embudo (nuevo → contactado → cotizado → confirmado / perdido / descartado), valor cotizado, presupuesto estimado del sitio, notas, WhatsApp directo, informe CSV.
- **Mensajes** (contactos de «Creemos una experiencia»): se muestran con su WhatsApp; estados, notas, informe CSV.
- **Clientes**: contactos unificados por número de WhatsApp (propuestas + mensajes), contratos confirmados e ingresos, informe CSV.
- **Avisos**: notificación por cada mensaje o propuesta nueva.

## Medir campañas
Enlaces con UTM en tus bios: `https://TU-DOMINIO/?utm_source=instagram&utm_medium=bio&utm_campaign=diciembre`

## Privacidad
Rastreo anónimo, sin IP, respeta «No rastrear», no corre en /admin. La política de datos ya lo menciona.

## Archivos
`src/routes/admin.tsx` · `src/components/admin/*` · `src/lib/admin*.ts` · `src/lib/rastreo*.ts` · `src/lib/fuentes.ts` · `src/components/Rastreo.tsx`
