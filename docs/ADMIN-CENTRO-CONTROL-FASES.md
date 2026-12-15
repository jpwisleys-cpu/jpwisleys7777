# Centro de control integral — JP Wisleys

## Ampliación incluida en el código

- Conserva la ruta `/admin`, la autenticación Supabase y el middleware `requireAdmin` existente.
- Añade secciones de Web/Contenido, Contratos y eventos, Finanzas y Artist Growth al panel existente.
- Añade un registro operativo común para contenido, enlaces sociales, servicios, tarifas, plantillas/contratos, contrataciones, eventos, incidencias, rider, metas, métricas y lanzamientos.
- Mantiene relación opcional con `admin_clients` y relación entre registros para enlazar versiones y expedientes.
- Cada creación/actualización genera auditoría. Los registros se archivan, no se eliminan.
- Tarifas nuevas reciben una versión incremental y apuntan a la versión anterior.
- Los contratos creados con estado `accepted` reciben un snapshot de condiciones y fecha de aceptación. El trigger impide alterar el snapshot aceptado.
- Los estados de contratación, evento y finanzas se guardan por separado en el payload del expediente.
- Añade libro de movimientos financieros append-only para anticipos, saldos, gastos, reembolsos, retenciones y aplicaciones de anticipos. Los movimientos no se editan ni eliminan; se corrigen con asientos compensatorios.
- Las consultas y mutaciones nuevas pasan por funciones servidor protegidas con el middleware de administrador.

## Migraciones en orden

1. `20261215110000_admin_crm.sql` — CRM persistente y sincronización de nuevos formularios web.
2. `20261215120000_admin_control_integral.sql` — registros operativos, libro financiero, auditoría, snapshots y protecciones.

Aplicar primero las migraciones anteriores existentes del proyecto. No ejecutar estas migraciones en una base distinta de la vinculada al proyecto.

## Límites que requieren configuración o desarrollo adicional antes de producción

- Las migraciones SQL deben aplicarse en Supabase/Lovable; no se ejecutaron contra la base remota desde este entorno.
- El CMS guarda contenido y marca elementos publicables, pero la publicación automática en cada componente público requiere conectar los componentes de la web al endpoint/vista pública correspondiente. No se debe mostrar contenido como publicado hasta completar esa conexión.
- El editor común es una base administrativa genérica; contratos PDF/firma, fusión de clientes, calendario visual, reglas automáticas completas de cancelación/reembolso, filtros avanzados y reportes XLSX/PDF especializados requieren pantallas y validaciones específicas adicionales.
- GA4, Spotify, SoundCloud y YouTube requieren credenciales OAuth/API autorizadas y configuración por el propietario. No se simulan datos ni se declaran conectadas.
- Los registros de finanzas deben vincularse al UUID del expediente/cliente mediante la capa específica de operaciones antes de usarlos para conciliación contable.
- No se incluye asesoría legal ni generación de contratos jurídicamente revisados; las plantillas y snapshots deben ser aprobados por el propietario.

## Verificación

Se revisó estáticamente la estructura y se añadieron migraciones ordenadas. No fue posible ejecutar `npm run build` ni Vitest en este entorno porque la instalación de dependencias excedió el tiempo disponible. Aplicar migraciones en entorno de staging y ejecutar build/tests antes de publicar.
