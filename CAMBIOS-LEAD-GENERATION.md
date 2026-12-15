# Rediseño «Creemos una experiencia» · JP WISLEYS

## Alcance
Se modificó la sección de contacto de la página principal. El resto de las secciones y el pie de página conservan su estructura.

## Experiencia
- Encabezado «CREEMOS UNA EXPERIENCIA».
- Titular «Hagamos que tu próximo evento sea inolvidable» y texto de contexto.
- CTA «QUIERO QUE ME CONTACTES» que despliega un panel Liquid Glass.
- Campos solicitados: nombre, código de país y WhatsApp; autorización de datos con enlace a la política.
- Colombia (+57) es el prefijo inicial. Se incluyen prefijos internacionales frecuentes y una opción para introducir otro código.
- Confirmación «¡SOLICITUD RECIBIDA!» únicamente después de persistir el registro.

## Backend y administración
- Reutiliza `contact_submissions` y el panel privado de administración existente.
- Registra nombre, WhatsApp internacional, consentimiento y `created_at`.
- Envía una notificación al WhatsApp administrativo si el proveedor está configurado.
- El panel privado lista nombre, número, fecha y estado; los registros antiguos conservan su visualización histórica.
- `idempotency_key` y un índice único evitan duplicados de una misma solicitud por doble clic o reintento.
- Si la notificación falla después de guardar, el lead permanece disponible en el panel para reenvío.

## Migración requerida
Aplicar `supabase/migrations/20261215100000_contact_lead_generation.sql` en la base de datos del proyecto antes de publicar. No se ejecutó sobre la base de datos real desde este entorno.

## Configuración
Para recibir avisos automáticos por WhatsApp, mantener configurado el proveedor existente (`CALLMEBOT_APIKEY` o `WHATSAPP_TOKEN` y `WHATSAPP_PHONE_NUMBER_ID`). Si no hay proveedor, los leads se guardan y quedan visibles en el panel; la notificación automática queda pendiente.

## Validación
Se actualizaron los tests unitarios del esquema y el mensaje administrativo. Build, lint y pruebas completas pendientes porque el ZIP no incluye `node_modules` y el entorno no dispone de las dependencias del proyecto.
