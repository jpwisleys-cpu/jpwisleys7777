# Auditoría técnica del administrador existente — JP WISLEYS

**Base revisada:** `JP-WISLEYS-PROYECTO-UNIFICADO-ADMIN.zip`  
**Alcance:** inspección estática del código, migraciones incluidas, documentación y componentes del sitio.  
**Fecha:** 15 de diciembre de 2026.

## 1. Dictamen ejecutivo

El proyecto ya tiene un administrador real y funcional, pero su alcance actual está concentrado en captación de contactos y analítica web. No es todavía un ERP/CRM integral de carrera artística.

La ampliación debe conservar el panel principal `/admin`, su autenticación por enlace mágico de Supabase y su middleware `requireAdmin`. También debe mantener el panel heredado de la web que utiliza `JP_MASTER_KEY`, sin crear una tercera entrada administrativa ni duplicar autenticación.

**No se modificó código de producción, autenticación, tablas ni migraciones en esta entrega.** El archivo `AGENTS.md` del proyecto establece expresamente que Lovable gestiona la base de datos y que no se deben editar manualmente `supabase/migrations/` ni `drizzle/`. No hay un conector Lovable disponible en este entorno y el ZIP no permite inspeccionar el esquema/RLS que está desplegado realmente. Por seguridad, la implementación de nuevas tablas y políticas debe ejecutarse desde Lovable después de inspeccionar el backend conectado.

## 2. Arquitectura administrativa encontrada

### Entrada principal: `/admin`

- Ruta: `src/routes/admin.tsx`.
- Interfaz: `src/components/admin/AdminApp.tsx`.
- Acceso: enlace mágico por Supabase Auth (`AdminLogin.tsx`).
- Autorización: `src/lib/admin-middleware.ts`, middleware `requireAdmin`.
- Allowlist: secreto de servidor `ADMIN_EMAILS` (correos separados por coma).
- Todas las funciones de datos pasan por `requireAdmin` en `src/lib/admin.functions.ts`.
- Consultas privadas: `src/lib/admin-datos.server.ts`, usando `supabaseAdmin` exclusivamente en servidor.

Pestañas actuales:

1. Resumen.
2. Analítica.
3. Propuestas.
4. Mensajes.
5. Clientes.
6. Notificaciones.

### Entrada heredada: panel dentro de la web

- Componente: `src/components/jp/AdminPanel.tsx`.
- Acceso desde el pie de página o `#admin`.
- Secreto: `JP_MASTER_KEY`.
- Validación en servidor y emisión de token HMAC de 8 horas en `src/lib/admin.server.ts`.
- Operaciones en `src/lib/admin-clave.functions.ts`.
- Conserva funciones de reenviar a WhatsApp y eliminar registros.

**Recomendación:** mantener este panel por compatibilidad durante la migración. No duplicar sus funciones dentro de otro login. Cuando el dashboard principal ya cubra el flujo legado, decidir expresamente si se conserva o se retira; no hacerlo como parte automática de esta ampliación.

## 3. Persistencia encontrada en el repositorio

El archivo `drizzle/schema.ts` está vacío y marcado como generado. El proyecto documenta que Lovable administra la base de datos.

Migraciones incluidas:

- `20261213100000_create_contact_submissions.sql`: tabla `contact_submissions`.
- `20261213100100_create_contract_requests.sql`: tabla `contract_requests`.
- `20261215090000_admin_and_whatsapp.sql`: estados de gestión, presupuesto, estado de WhatsApp e índices.
- `20261215100000_contact_lead_generation.sql`: idempotencia y ajustes del formulario de contacto.
- `docs/admin-migracion.sql`: referencia para `site_visits`, `site_events`, `admin_notifications` y campos de analítica/gestión de leads.

Las tablas funcionales identificadas en el código y migraciones son:

| Tabla | Uso actual |
|---|---|
| `contact_submissions` | Mensajes del formulario público. |
| `contract_requests` | Solicitudes de contratación recibidas desde el formulario público; no son contratos aceptados. |
| `site_visits` | Visitas anónimas y origen de tráfico. |
| `site_events` | Interacciones anónimas del sitio. |
| `admin_notifications` | Avisos internos de mensajes y propuestas. |

Las tablas de analítica/avisos están definidas en `docs/admin-migracion.sql`; el repositorio no demuestra por sí solo que esa migración ya se haya aplicado en el backend desplegado.

Las tablas de mensajes y solicitudes tienen RLS habilitada y no incluyen políticas públicas en las migraciones revisadas. Las operaciones administrativas se realizan desde el servidor con service role. No exponer nunca `SUPABASE_SERVICE_ROLE_KEY` al navegador.

## 4. Funcionalidades existentes y límites

| Área solicitada | Estado real encontrado |
|---|---|
| Dashboard | Existe resumen de visitas, visitantes, leads, conversión y clics; periodos predefinidos 7/30/90/365 días. No hay intervalo personalizado ni todos los indicadores financieros solicitados. |
| Analítica web | Existe analítica anónima de fuentes, UTM, páginas, dispositivos, navegadores, países/ciudades, acciones y propuestas. No atribuye contactos manuales a visitas. |
| Propuestas | Existe listado de solicitudes web y edición de estado/notas/cotización. No es un contrato aceptado. |
| Mensajes | Existe listado de contactos, estado y notas. |
| Clientes | Es una agrupación calculada en memoria a partir de propuestas y mensajes, usando teléfono/correo/nombre. No existe ficha persistente, registro manual, fusiones ni historial CRM. |
| Contratos | No se encontró entidad de contrato aceptado, plantilla versionada ni snapshot contractual. `contract_requests` almacena solicitudes. |
| Eventos | No se encontró módulo ni tabla propia de eventos, calendario, aplazamientos o reprogramaciones. |
| Finanzas | No se encontró libro de pagos, gastos, anticipos, saldos o reembolsos. Los importes de presupuesto/cotización no equivalen a movimientos de caja. |
| CMS | No se encontró CMS administrativo. El contenido público está principalmente definido en código. |
| Redes sociales | La lista `REDES` está en `src/lib/datos-jp.ts`; no existe CRUD administrativo. |
| Servicios y tarifas | `TARIFAS` y `CONDICIONES` están definidas en `src/lib/datos-jp.ts`; el diseño de billetes está en `src/components/jp/TarifasBilletes.tsx`. No hay versionado persistente de precios. |
| Rider | Los textos/modelos están en `src/lib/datos-jp.ts`; imágenes y presentación están en `src/components/jp/Comercial.tsx`. No existe editor administrativo ni catálogo persistente. |
| Artist Growth | No se encontró módulo de metas, lanzamientos o evolución artística. |
| Reportes | Hay exportación CSV y opción de imprimir/guardar PDF desde el navegador. No se encontró exportación XLSX nativa. |
| Notificaciones | Existe bandeja con lectura/no lectura; los tipos actuales cubren mensajes, propuestas y sistema. |
| Integraciones | No se encontró conexión verificada con GA4, Spotify, SoundCloud API ni YouTube Analytics para datos privados. |

## 5. Contenido público actualmente codificado

- Tarifas, condiciones, redes, datos de contacto, datos de rider y sets: `src/lib/datos-jp.ts`.
- Diseño público de tarifas: `src/components/jp/TarifasBilletes.tsx`.
- Rider público, fotografías y descarga imprimible: `src/components/jp/Comercial.tsx`.
- Iconos de redes: `src/components/jp/IconoRed.tsx`.
- Formulario de contratación: `src/components/jp/Contratacion.tsx`.
- Pie y enlaces sociales: `src/components/jp/ContactoPie.tsx`.

Para conseguir sincronización real, no basta con crear pantallas de edición: el frontend público debe dejar de depender de esos valores hardcodeados y leer una fuente persistente publicada, mediante un endpoint público de solo lectura o políticas RLS estrictamente limitadas a datos públicos activos. Las operaciones de escritura deben permanecer protegidas por `requireAdmin`.

## 6. Riesgos que deben evitarse

1. **No convertir solicitudes en contratos por cambio de estado.** La aceptación debe generar un contrato con snapshot de precio, condiciones, obligaciones y versión de plantilla.
2. **No usar un único campo `status` para todo.** Contratación, evento y estado financiero deben ser independientes.
3. **No guardar los pagos como un total editable.** Registrar movimientos inmutables o auditables con fecha, importe, método, referencia y comprobante.
4. **No calcular ingresos definitivos con anticipos sujetos a reprogramación o reembolso.** Separar dinero recibido, saldo pendiente, fondos retenidos, reembolsos y valores aplicados a otra fecha.
5. **No sobrescribir la tarifa histórica.** Cada cambio crea una nueva versión con vigencia; el contrato conserva el snapshot aceptado.
6. **No duplicar clientes.** La ficha CRM debe ser una entidad persistente y los leads existentes deben poder vincularse a ella mediante FK nullable, conservando su origen y datos originales.
7. **No borrar eventos cancelados ni sus movimientos.** Registrar incidencias y transiciones cronológicas.
8. **No mostrar cifras ficticias.** Si no existe fuente de datos, mostrar “Sin datos” o “Integración no conectada”, no ceros o datos de demostración engañosos.
9. **No abrir políticas públicas para tablas privadas.** El acceso a datos privados debe seguir siendo server-side y autorizado.
10. **No alterar archivos generados ni migraciones manualmente.** Respetar `AGENTS.md` y solicitar los cambios de esquema a Lovable.

## 7. Modelo funcional propuesto para que Lovable lo contraste con el backend real

Los siguientes nombres son conceptos, no una orden de crear tablas duplicadas. Lovable debe buscar equivalentes en el esquema desplegado antes de decidir.

- `clients`: ficha persistente de cliente.
- `client_interactions`: historial comercial y notas.
- `contract_requests`: reutilizar la tabla existente; añadir `client_id` nullable si procede.
- `contracts`: contrato aceptado con snapshot inmutable de términos y tarifa.
- `events`: presentación vinculada a cliente y contrato, con fecha original y fecha vigente.
- `event_history` o entidad equivalente: transiciones de estado, aplazamientos, reprogramaciones y cancelaciones.
- `financial_transactions`: pagos, gastos y reembolsos con referencias a evento/contrato y evidencia.
- `services` + `service_price_versions`: catálogo y versiones históricas de tarifas.
- `artist_content` / `website_content`: contenido público versionado o por clave.
- `social_links`: enlaces sociales administrables y ordenables.
- `rider_items`: categorías, equipos, modelos, imágenes y orden.
- `artist_goals` y `music_releases`: objetivos y lanzamientos.
- `audit_logs`: trazabilidad de operaciones administrativas críticas.

La tabla `admin_notifications` ya existe en el diseño del proyecto y debe ampliarse/reutilizarse si es posible, no duplicarse.

## 8. Orden recomendado de implementación

### Fase 0 — verificación del backend real (bloqueante)

1. Abrir el proyecto conectado en Lovable.
2. Inspeccionar tablas, constraints, índices, triggers, Storage y políticas RLS efectivamente desplegadas.
3. Comparar con las migraciones del repositorio.
4. Identificar diferencias antes de proponer DDL.
5. Confirmar que `/admin` y el panel heredado siguen operativos.

### Fase 1 — control del contenido público

1. CMS de identidad, textos, biografía, contacto y botones.
2. CRUD de redes sociales.
3. Catálogo de servicios y tarifas con historial de versiones.
4. Editor del rider técnico con categorías y modelos existentes.
5. Endpoint público de lectura que solo devuelva campos publicados/activos.
6. Conectar gradualmente el sitio público al contenido persistente, con fallback controlado para no dejar la página vacía durante el despliegue.

### Fase 2 — CRM y operación comercial

1. Crear ficha persistente de cliente y registro manual.
2. Vincular leads web existentes sin perder `visitor_id`, origen ni fechas.
3. Detectar posibles duplicados por teléfono/correo y permitir fusión auditada.
4. Crear contratos aceptados desde solicitudes confirmadas, con snapshot.
5. Crear eventos y vistas de calendario/lista.

### Fase 3 — incidencias y finanzas

1. Separar estado de contratación, evento y finanzas.
2. Registrar cancelaciones con responsable, causa y acuerdo.
3. Gestionar reprogramación sobre el mismo evento, conservando fechas anteriores.
4. Registrar reembolsos solo al guardar importe, fecha y evidencia.
5. Construir libro de movimientos y conciliación sin duplicar anticipos.
6. Alertas y pendientes derivados de datos reales.

### Fase 4 — analítica, crecimiento y reportes

1. Completar embudo y origen comercial, diferenciando leads digitales/manuales.
2. Metas y lanzamientos.
3. Integraciones oficiales solo después de autorización y credenciales.
4. Reportes CSV/XLSX/PDF con filtros y permisos.

## 9. Criterios de aceptación globales

- Se conserva `/admin`, su login por enlace mágico y `requireAdmin`.
- Se conserva temporalmente el panel heredado `JP_MASTER_KEY`; no aparece una tercera autenticación.
- No hay tablas ni módulos duplicados cuando ya existe una entidad equivalente.
- Las operaciones privadas pasan por funciones de servidor con autorización.
- Los cambios públicos solo se publican cuando el administrador los guarda/publica.
- Los contratos aceptados y las versiones de tarifas no cambian retroactivamente.
- Las transiciones de estado, pagos, reembolsos y fusiones quedan auditadas.
- No hay botones sin acción, datos demo presentados como reales ni estadísticas inventadas.
- Se ejecutan pruebas de autorización, RLS, integridad relacional, idempotencia y flujos financieros antes del despliegue.
- La página pública conserva su diseño e identidad JP WISLEYS, salvo los datos que el CMS administre.

## 10. Limitación de esta auditoría

Esta revisión es estática y se basa en el ZIP. No incluye conexión al proyecto Supabase/Lovable desplegado, por lo que no confirma qué migraciones ya se aplicaron, qué datos reales existen ni cuáles son las políticas RLS efectivas en producción. Esa verificación debe realizarse dentro del proyecto Lovable antes de aplicar cambios de esquema.
