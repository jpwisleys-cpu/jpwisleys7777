# Revisión para Lovable (15-dic-2026)

## Causa de que la vista previa no cargara
`src/lib/admin.functions.ts` definía `const admin = () => createServerFn(...).middleware([requireAdmin])` y
luego usaba `admin().handler(...)`. El compilador de TanStack Start solo reconoce la cadena
`createServerFn(...)` escrita directamente; con el envoltorio no recorta el cuerpo de `handler` en el
bundle del navegador. Así `admin-datos.server` -> `admin-servidor.server` -> `@tanstack/react-start/server`
terminaba en el cliente y `vite build` abortaba ("Import denied in client environment").

Arreglo: se escribe `createServerFn({ method: "POST" }).middleware([requireAdmin])` en cada función.

## Otros arreglos (no bloqueaban el build)
- 14 errores de `tsc --noEmit` (strict): `ContactoPie.tsx`, `ui.tsx`, `analitica.ts`, `admin-servidor.server.ts`,
  `admin-datos.server.ts`, `rastreo.functions.ts`, `admin-clave.functions.ts` (props `asistentes`/`observaciones` inexistentes).
- Test `rider-tecnico` fallaba: buscaba "RIDER TÉCNICO" pero el HTML trae "Rider técnico" (la mayúscula es CSS).

## Resultado
build OK · tsc 0 errores · vitest 34/34 · /, /admin y /politica-datos cargan sin errores en Chromium.

## Pendientes / avisos (requieren acción tuya en Lovable)
1. Sin variables `VITE_SUPABASE_URL` / `VITE_SUPABASE_PUBLISHABLE_KEY` (el zip no trae `.env`), la portada carga pero `/admin` se rompe. Debe estar conectado Lovable Cloud/Supabase.
2. `docs/admin-migracion.sql` NO está en `supabase/migrations/`: hay que pedirle a Lovable que la aplique; si no, faltan las tablas `site_visits`, `site_events`, `admin_notifications` y los estados `leido/cotizado/...` violan el CHECK actual.
3. Secretos: `ADMIN_EMAILS` (nuevo /admin), `JP_MASTER_KEY` (panel antiguo), y WhatsApp (`CALLMEBOT_APIKEY` o `WHATSAPP_*`).
4. `originales/` (11 MB) y `docs/`, `*.md` sueltos no los usa la app; conviene sacarlos del repo.
5. ESLint: 508 avisos solo de formato (prettier); se arregla con `npm run format`.
6. `.inputValidator()` está marcado como obsoleto (usar `.validator()`); funciona, solo da warnings.

## Actualización: /admin con llave maestra (sin ADMIN_EMAILS)
`/admin` ya no usa enlace mágico ni ADMIN_EMAILS: pide la llave maestra (secreto JP_MASTER_KEY), emite un token de 8 h
guardado en sessionStorage y `requireAdmin` lo valida en el servidor (cabecera x-jp-admin-token).
Archivos: `admin-middleware.ts`, `admin-sesion.ts` (nuevo), `AdminLogin.tsx`, `AdminApp.tsx`.
Para el panel de /admin solo hace falta JP_MASTER_KEY (ADMIN_MASTER_KEY no se usa).
