# Centro de control integral — JP Wisleys

Esta ampliación reutiliza el acceso `/admin`, la autenticación y el middleware de autorización existentes. No crea usuarios ni una segunda pantalla de acceso.

## Migraciones

Aplicar en Supabase, en orden y primero en un proyecto de pruebas:

1. `20261215110000_admin_crm.sql` — fichas CRM, interacciones y sincronización de formularios.
2. `20261215120000_admin_control_integral.sql` — registros operativos, libro de movimientos, auditoría y protección inicial de snapshots.
3. `20261215130000_admin_workflows.sql` — historial cronológico, vista pública filtrada, incidencias transaccionales, reembolsos con evidencia, retención de anticipos y fusión de clientes.

No aplicar estas migraciones en producción sin respaldo de la base de datos.

## Módulos del administrador

- **Resumen y analítica:** combina métricas digitales existentes con clientes, contrataciones, eventos y movimientos registrados. No atribuye navegación a contactos manuales.
- **CRM / Clientes:** registro manual, contactos heredados de formularios, prevención de duplicados, notas cronológicas y fusión de fichas conservando referencias históricas.
- **Web / Contenido:** contenido biográfico, enlaces sociales, servicios, tarifas versionadas y equipos del rider.
- **Contratos y eventos:** plantillas, contratos, contrataciones y eventos. Un contrato debe estar relacionado con un cliente; un evento debe estar relacionado con una contratación.
- **Incidencias:** cancelación, aplazamiento y reprogramación mediante una operación transaccional en Supabase. Los estados de contratación, evento y finanzas se guardan por separado.
- **Finanzas:** libro append-only. Los reembolsos y retenciones se realizan mediante procedimientos validados, no como simples cambios de estado.
- **Artist Growth:** metas, métricas manuales con fuente y lanzamientos. Las APIs externas no se consideran conectadas sin credenciales y autorización.
- **Reportes:** exportación CSV compatible con Excel y opción de imprimir/guardar PDF desde el navegador.

## Publicación de contenido

La migración 1300 crea la vista `jp_public_content`. Solo expone filas marcadas como públicas y pertenecientes a `site_content`, `social_link`, `service`, `tariff` o `rider_item`. Los registros financieros, clientes, contratos y movimientos no se exponen en esa vista.

Convenciones que consume la web pública:

- `site_content`: el título debe coincidir con `Sobre el artista`, `Trayectoria profesional`, `Identidad musical`, `Propuesta artística` o `WhatsApp`. La descripción se guarda en el campo de detalle. Para WhatsApp, la URL se guarda como enlace `https://`.
- `social_link`: título = nombre de plataforma; detalle = username; URL = perfil oficial. La página usa los registros públicos activos.
- `tariff`: título = nombre exacto de la tarifa pública; valor = importe numérico en COP. Para servicios “por propuesta”, deja el valor vacío.
- `service`: título y descripción se muestran en servicios.
- `rider_item`: título = equipo/requisito; detalle = descripción; URL = imagen pública HTTPS opcional.

Para que una fila se publique, marcar “Marcar para publicación pública” y mantener el estado `active` o `published`. Desmarcar o archivar la fila la retira de la vista pública.

## Flujos financieros

- La cancelación atribuible a JP Wisleys genera una obligación `refund_due` por el anticipo recibido neto de devoluciones registradas.
- La cancelación atribuible al contratante deja el anticipo `deposit_reschedulable`.
- Mutuo acuerdo, causa externa o responsabilidad no determinada dejan la resolución financiera pendiente.
- Una reprogramación conserva el expediente y la fecha original, actualiza la fecha actual, incrementa el contador y registra el anticipo aplicado.
- Una devolución solo se registra con referencia y URL de evidencia. El servidor no permite superar el reembolso pendiente.
- La retención del anticipo del cliente exige que el evento esté cancelado, la responsabilidad sea del contratante y exista una explicación del acuerdo/cláusula.
- Los movimientos no se borran ni editan. Los errores se corrigen con movimientos compensatorios.

## Configuración externa y límites

- Las migraciones remotas deben ejecutarse en el proyecto Supabase correcto. Esta entrega no tiene acceso a las credenciales de producción y no las ejecuta.
- Google Analytics 4, Spotify, SoundCloud y YouTube requieren credenciales/API autorizadas. El módulo permite registrar métricas manuales con procedencia; no simula una conexión.
- Los CSV pueden abrirse en Excel. La exportación XLSX nativa no está incluida en este paquete.
- “Imprimir / Guardar PDF” utiliza el diálogo de impresión del navegador.
- La firma electrónica, envío legal de contratos y almacenamiento de comprobantes requieren integración y/o servicio externo que no está configurado en este repositorio.

## Validación antes de publicar

1. Aplicar las tres migraciones en una copia de pruebas.
2. Verificar que el correo administrador existente sigue siendo el único autorizado.
3. Crear un cliente manual y confirmar detección de duplicados y fusión.
4. Crear contratación y evento vinculados.
5. Probar cancelación atribuible al artista, al contratante y por mutuo acuerdo.
6. Probar reprogramación y comprobar que no se duplica la contratación.
7. Registrar reembolso parcial y total con evidencia.
8. Comprobar que un contrato aceptado y una tarifa histórica no se pueden sobrescribir.
9. Publicar un enlace social, una tarifa y un equipo del rider y comprobar la página pública.
10. Confirmar que un usuario anónimo no puede leer CRM, contratos ni finanzas.
