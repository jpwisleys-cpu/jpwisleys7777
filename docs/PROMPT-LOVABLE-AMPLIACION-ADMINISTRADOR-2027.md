# Prompt de implementación para Lovable — Ampliación del administrador JP WISLEYS

Trabaja sobre el proyecto Lovable conectado y sobre el administrador que ya existe. Esta instrucción es para ejecutar una ampliación real, persistente y progresiva; no para crear una maqueta.

## Regla innegociable

**AMPLÍA EL ADMINISTRADOR EXISTENTE. NO CREES OTRO ADMINISTRADOR, LOGIN, AUTENTICACIÓN, USUARIO ADMIN, PANEL NI SISTEMA DE SEGURIDAD.**

Antes de escribir código o DDL, inspecciona el proyecto y el backend real conectado. Contrasta las tablas, relaciones, constraints, índices, Storage, triggers y políticas RLS desplegadas con el repositorio. Reutiliza las entidades y componentes existentes. No supongas que el ZIP refleja exactamente la base de datos desplegada.

## Arquitectura existente que debes conservar

La revisión del repositorio identificó:

- Dashboard principal en `/admin`.
- `src/components/admin/AdminApp.tsx` como contenedor del panel.
- Login por enlace mágico de Supabase en `AdminLogin.tsx`.
- Middleware `requireAdmin` en `src/lib/admin-middleware.ts`, que autoriza los correos incluidos en el secreto `ADMIN_EMAILS`.
- Funciones administrativas protegidas en `src/lib/admin.functions.ts`.
- Consultas de servidor en `src/lib/admin-datos.server.ts` con `supabaseAdmin`.
- Panel heredado dentro de la página en `src/components/jp/AdminPanel.tsx`, protegido por `JP_MASTER_KEY`, con token HMAC de 8 horas y funciones para reenviar WhatsApp/eliminar registros.
- Tablas existentes en el repositorio: `contact_submissions`, `contract_requests`, `site_visits`, `site_events`, `admin_notifications`.
- El módulo Clientes actual agrupa leads por teléfono/correo/nombre; todavía no es una ficha CRM persistente.
- Tarifas, redes y rider están codificados principalmente en `src/lib/datos-jp.ts`; el render público está en `TarifasBilletes.tsx` y `Comercial.tsx`.

Estos son hallazgos del repositorio, no sustituyen la inspección del backend desplegado. Si el backend ya contiene entidades adicionales, reutilízalas.

## Reglas de seguridad y proyecto

1. Conserva el login `/admin`, `requireAdmin`, `ADMIN_EMAILS`, RLS y el uso de service role solo en servidor.
2. Conserva el panel heredado `JP_MASTER_KEY` mientras se migra su funcionalidad. No crees un tercer acceso.
3. No envíes `SUPABASE_SERVICE_ROLE_KEY`, `JP_MASTER_KEY` ni secretos al navegador.
4. Cada server function privada debe comprobar `requireAdmin` antes de leer o escribir.
5. No abras políticas públicas de lectura/escritura para clientes, contratos, pagos, notas o información financiera.
6. Para el contenido público, implementa lectura pública de campos publicados/activos mediante un endpoint de servidor limitado o políticas SELECT estrictamente acotadas; nunca escritura pública.
7. Respeta `AGENTS.md`: Lovable gestiona el esquema de base de datos. Genera/aplica cambios de base de datos desde Lovable, no edites manualmente `supabase/migrations/` ni `drizzle/`.
8. No edites archivos generados automáticamente.
9. No borres datos históricos, no sobrescribas contratos aceptados y no hagas cambios retroactivos de precios.
10. No uses datos ficticios. Cuando no exista fuente, muestra “Sin datos” o “Integración no conectada”.
11. Implementa acciones reales con validación, estados de carga, errores, confirmación de acciones destructivas y trazabilidad.
12. Mantén intactas las secciones públicas no relacionadas y la identidad visual JP WISLEYS.

## Fase 0 — auditoría obligatoria antes de implementar

- Inspecciona el esquema desplegado y RLS.
- Confirma qué migraciones del repositorio ya se aplicaron.
- Comprueba las relaciones actuales de `contact_submissions` y `contract_requests`.
- Comprueba Storage y cómo se sirven imágenes públicas.
- Mapea los módulos existentes y evita duplicados.
- Presenta una lista breve de entidades reutilizadas, entidades que faltan y cambios necesarios.
- No ejecutes DDL hasta finalizar esta comprobación.

## Fase 1 — contenido público administrable

Amplía el `/admin` existente con módulos integrados al mismo shell y a la misma autenticación:

### CMS

- Nombre artístico JP Wisleys, logotipo, fotos, fondos, biografía, descripciones, géneros y textos informativos.
- Datos de contacto, teléfono, WhatsApp, enlace, mensaje predeterminado, correo y textos de botones.
- Versionado/publicación de cambios; borrador no debe reemplazar contenido público hasta publicar.

### Redes sociales

CRUD de plataformas, nombre visible, username, URL, icono/identificador, color de marca si aplica, orden y visibilidad.

### Servicios y tarifas

CRUD de servicios, precios, descripciones, ciudades, viáticos, duración, horas adicionales, activación, programación de vigencia y consulta de versiones históricas. El diseño público de billetes debe conservarse. Cada cambio de precio crea una versión nueva. Las solicitudes y contratos existentes conservan su valor original.

### Rider técnico

CRUD de categorías y equipos con marca, modelo exacto, nombre, descripción, imagen, estado de aceptación, observaciones y orden. Conservar los modelos y especificaciones existentes. No inventar compatibilidades. Las imágenes deben ser reales, identificables y correctas para el modelo. Sincronizar el rider publicado con la sección pública desplegable existente.

### Sincronización pública

Conectar las secciones públicas a contenido persistente publicado. Evitar valores duplicados hardcodeados como fuente principal. Implementar fallback seguro al contenido vigente si el CMS aún no tiene datos, para evitar una página vacía durante el despliegue.

## Fase 2 — CRM y contrataciones

### CRM persistente

- Crear/usar una entidad persistente de clientes solo si no existe una equivalente.
- Botón “REGISTRAR NUEVO CLIENTE”.
- Permitir origen: web, Instagram, WhatsApp, TikTok, Facebook, referido, amistad, contacto personal, empresario, cliente anterior, llamada, presencial u otro personalizado.
- Guardar nombre, empresa, teléfono, WhatsApp, correo, ciudad, país, tipo, observaciones, fecha de registro y último contacto.
- Vincular mensajes y solicitudes existentes mediante una relación nullable sin perder `visitor_id`, origen ni datos originales.
- Detectar duplicados por teléfono y correo. Permitir fusionar con confirmación y registro de auditoría, conservando todo el historial.
- La ficha individual debe mostrar cronología, mensajes, solicitudes, contratos, eventos, pagos, saldos, reembolsos y observaciones.

### Contratos

Una solicitud recibida no es un contrato. Cuando una solicitud se acepte, permitir crear un contrato vinculado al cliente y evento. Guardar un snapshot inmutable de artista, contratante, servicio, tarifa/version, fecha, lugar, valor, anticipo, saldo, duración, viáticos, transporte, obligaciones, cancelación, reprogramación, rider y cláusulas. Mantener versión de plantilla e historial de modificaciones.

### Eventos

Crear/usar entidad de eventos vinculada a cliente y contrato. Vistas calendario, lista y tabla. Guardar fecha original y fecha vigente, hora, ciudad, lugar, dirección, tipo, valor, estado de contratación, estado del evento y estado financiero.

No crear una contratación duplicada cuando se reprograme un evento.

## Fase 3 — incidencias y finanzas

Mantén tres estados independientes:

**Estado de contratación:** solicitud recibida, negociación, confirmada, aplazada, cancelada, finalizada.

**Estado del evento:** programado, confirmado, aplazado, reprogramado, cancelado, realizado.

**Estado financiero:** anticipo pendiente, anticipo recibido, saldo pendiente, pago completo, reembolso pendiente, reembolso realizado, anticipo sujeto a reprogramación, anticipo retenido según contrato, anticipo aplicado a nueva fecha.

### Cancelaciones

- Si la responsabilidad es de JP Wisleys: generar obligación de devolver el anticipo efectivamente recibido; solo marcar reembolso realizado cuando se registre fecha, importe y comprobante.
- Si la responsabilidad es del contratante: marcar el anticipo sujeto a reprogramación; registrar aceptación/rechazo de nueva fecha. Si no desea reagendar, permitir registrar retención conforme al contrato aceptado.
- Mutuo acuerdo, fuerza mayor u otra causa externa: dejar resolución pendiente hasta documentar el acuerdo. No aplicar reglas automáticamente.
- Plazo de reprogramación configurable solo si existe una condición contractual aprobada; no inventar plazos.

### Historial

Registrar cronológicamente solicitud, negociación, confirmación, anticipos, cambios de fecha, aplazamientos, cancelación, responsable, motivo, acuerdos, reembolsos, comprobantes, pagos y realización.

### Finanzas

Registrar cada pago, gasto y reembolso como movimiento individual con fecha, importe, método, referencia, comprobante y relación con contrato/evento/cliente. Diferenciar valor contratado, dinero recibido, dinero pendiente, gastos, reembolsos, anticipos sujetos a reprogramación y neto estimado. No duplicar anticipos al reprogramar. No contabilizar como ingreso definitivo un anticipo con resolución pendiente.

Crear alertas para reembolsos, saldos, anticipos sin conciliación, eventos aplazados y reprogramaciones pendientes.

## Fase 4 — analítica, origen, crecimiento y reportes

- Ampliar el dashboard con métricas reales de eventos, contratos y finanzas; filtros por día, semana, mes, año e intervalo personalizado.
- Mantener visitantes digitales separados de clientes manuales.
- Embudo: visitantes → interesados → contactos → solicitudes → contrataciones → eventos realizados, solo cuando existan datos verificables.
- Comparar origen digital/directo con clientes, contrataciones, eventos, valor acordado, dinero recibido, ticket promedio, frecuencia y ciudades.
- Artist Growth: metas mensuales/trimestrales/anuales, seguidores, audiencias, presentaciones, ciudades, escenarios, lanzamientos y reproducciones verificadas.
- Integraciones Spotify, SoundCloud, YouTube y GA4 solo mediante APIs oficiales y credenciales autorizadas. Identificar fuente y fecha de actualización. Si no hay conexión, habilitar captura manual etiquetada como tal.
- Reportes CSV, Excel y PDF con filtros.
- Notificaciones internas leídas/no leídas e historial.

## Diseño del administrador

- Negro/grafito, superficies Liquid Glass, transparencia, desenfoque sutil, bordes finos, reflejos discretos, blanco y dorado champagne.
- Navegación clara por módulos, no una pared de tarjetas.
- Tablas con búsqueda, filtros, orden, paginación y detalle lateral/modal.
- Responsive para móvil, tablet y escritorio.
- Mantener coherencia con el diseño actual y evitar rediseñar secciones públicas no relacionadas.

## Integridad y pruebas obligatorias

- No confundir solicitudes con contratos aceptados.
- No confundir visitantes con clientes.
- No usar un único estado para contratación, evento y finanzas.
- No sobrescribir condiciones contractuales aceptadas.
- No modificar tarifas históricas.
- No borrar eventos cancelados ni movimientos financieros.
- No marcar reembolso realizado sin evidencia registrada.
- No duplicar pagos ni anticipos al reprogramar.
- No mostrar valores de prueba como datos reales.
- Auditar acciones críticas y registrar actor/fecha.
- Probar autorización de cada server function, RLS, integridad de FK, duplicados, fusión, idempotencia, versionado, cancelación, reprogramación, reembolso y reportes.
- Ejecutar lint, tests y build; corregir errores antes de cerrar.

## Entrega por fase

Al terminar cada fase:

1. Indica los archivos/componentes reutilizados y modificados.
2. Indica las tablas existentes reutilizadas y las nuevas entidades que realmente fueron necesarias.
3. Resume cambios de RLS y justifica por qué no exponen información privada.
4. Describe pruebas ejecutadas y resultados reales.
5. Señala claramente cualquier función pendiente o integración no conectada.
6. No declares una función terminada si solo existe la interfaz.

**Comienza por la Fase 0. No crees un segundo administrador ni apliques cambios de esquema sin auditar primero el backend conectado.**
