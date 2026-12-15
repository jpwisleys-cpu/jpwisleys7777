# Ampliación inicial del administrador — CRM

Esta entrega amplía el administrador ya existente. La base de datos es administrada por Lovable: el SQL incluido es una especificación para que Lovable aplique los cambios, no una migración que deba ejecutarse manualmente desde este repositorio. No crea un segundo login, usuario, ruta administrativa ni sistema de permisos.

## Incluido en esta fase

- CRM persistente en `admin_clients`.
- Registro manual de clientes desde el módulo **CRM / Clientes**.
- Campos de contacto, empresa, ciudad/país, tipo, procedencia, estado comercial y observaciones.
- Validación para exigir al menos teléfono, WhatsApp o correo.
- Detección preventiva de duplicados por teléfono y correo antes de insertar.
- Sincronización automática de nuevos mensajes y solicitudes web hacia el CRM mediante triggers de base de datos.
- Importación inicial de contactos históricos de formularios sin coincidencias existentes.
- Historial cronológico de interacciones del CRM.
- Diferenciación entre ficha manual, cliente sincronizado desde web y contacto histórico virtual aún no persistido.
- Conservación de formularios históricos y de las tablas existentes.

## Migración requerida

Solicitar a Lovable que aplique en la base de datos el esquema descrito en:

`docs/ADMIN-CRM-SCHEMA-PARA-LOVABLE.sql`

El esquema crea las tablas `admin_clients` y `admin_client_interactions`, activa RLS sin políticas públicas (el servidor usa la clave service-role), instala triggers para formularios y incluye una importación inicial de registros existentes.

## Seguridad y arquitectura

- Las operaciones del CRM pasan por funciones servidor protegidas con el middleware `requireAdmin` existente.
- No se expone la clave service-role al navegador.
- No se modifica el login, la lista `ADMIN_EMAILS`, las políticas de las tablas públicas ni la ruta `/admin`.
- Los contactos web se identifican por su procedencia comercial; no se les atribuyen visitas o comportamiento digital si no hay evidencia.

## Pendiente para las siguientes fases

Este CRM es la base relacional. Aún falta desarrollar y conectar: fichas completas de contratos, contrataciones/eventos, calendario, estados independientes de contratación/evento/finanzas, reprogramaciones, cancelaciones, reembolsos, pagos/gastos, CMS de la web, tarifas versionadas, rider editable, artist growth, integraciones externas y reportes avanzados.
