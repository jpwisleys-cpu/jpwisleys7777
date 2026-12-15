# Historial de cambios por tema

Unión de los documentos `CAMBIOS-*.md` en un solo archivo. El resumen por versión está en `CHANGELOG.md`.

---

## Cambios — Biografía cinematográfica + firma oficial

| Archivo | Cambio |
|---|---|
| `src/components/jp/Portada.tsx` | Sección #bio: escena sticky, tarjeta Liquid Glass, marquesina final y encabezado con la firma. |
| `src/styles.css` | Estilos de la escena, tarjeta oscura Liquid Glass, marquesina y `.firma-jp`. |
| `src/lib/datos-jp.ts` | Constantes `FIRMA_JP`, `FIRMA_JP_ANCHO`, `FIRMA_JP_ALTO`. |
| `src/components/jp/ui-jp.tsx` | Componente reutilizable `<FirmaJP />`. |
| `public/jp-firma.webp` | Firma sin fondo, optimizada para la web (1200 px). |
| `public/jp-firma.png` | Firma sin fondo, calidad completa (para otros usos). |

## Usar la firma en otro lugar de la página
```tsx
import { FirmaJP } from "@/components/jp/ui-jp";
<div className="w-40"><FirmaJP /></div>   // el ancho lo controla el contenedor
```

## Aplicar
**Copiar:** pega las carpetas de este paquete sobre tu proyecto, respetando rutas.
**Git (solo texto):** `git apply biografia-scroll.patch` y copia a mano los dos archivos de `public/`.

---

## Cambios de experiencia: contratación JP WISLEYS

## Interfaz
- Se reemplazaron los selectores de opciones múltiples por pistas horizontales de cápsulas seleccionables.
- La opción activa se distingue con un indicador visual dorado que cambia al seleccionar otra respuesta.
- El selector de tipo de evento conserva los precios y la etiqueta «Por propuesta».
- Duración, asistentes y país usan el mismo patrón de selección horizontal.
- Se mantuvieron los campos de texto, fecha y hora como controles apropiados para esos datos.

## Proceso de contratación
- Los cinco pasos se redujeron a cápsulas compactas: Solicitud, Revisión, Anticipo, Contrato y Firma.
- Se retiraron las descripciones largas visibles para ahorrar espacio, especialmente en móvil.
- En pantallas pequeñas, las cápsulas pueden desplazarse horizontalmente sin crear una columna alta de tarjetas.

## Lógica preservada
- No se modificaron tarifas, reglas de presupuesto ni cálculo del anticipo.
- Se mantuvieron validaciones, calendario, campos obligatorios, consentimiento de datos, descarga del contrato, guardado de solicitud y apertura de WhatsApp.
- Los selectores siguen enviando los mismos valores que espera el esquema actual.

## Verificación
- Revisión estática de los cambios realizada.
- No se ejecutaron build, lint ni pruebas porque el proyecto no incluye `node_modules` en este entorno.

---

## Presupuesto destacado y confirmación personalizada

## Cambios incluidos

- El presupuesto estimado ahora ocupa todo el ancho disponible y utiliza tipografía grande y adaptable.
- Junto al importe aparece un círculo verde translúcido con efecto de vidrio esmerilado y el símbolo `$` blanco.
- El anticipo se calcula dinámicamente como el 50% del presupuesto.
- El mensaje inferior incorpora el nombre y el WhatsApp escritos por el cliente.
- Se muestra la aclaración de que el formulario es una solicitud y no una reserva confirmada.
- Se explica que, si ambas partes llegan a un acuerdo, se enviará una copia del contrato y las instrucciones para confirmar el anticipo.
- Se añadió la firma original en `public/firma-jp-wisleys.png`.

## Archivos modificados

- `src/components/jp/Contratacion.tsx`
- `public/firma-jp-wisleys.png`
- `CHANGELOG.md`

## Validación

La estructura del código y los recursos se actualizaron. Ejecutar `npm install`, `npm run build`, `npm run lint` y `npm test` antes de publicar. También validar el presupuesto y el mensaje en móvil y escritorio.

---

## Ajustes de interferencia y rendimiento móvil

## Interferencia de la propuesta musical

- `src/components/jp/PropuestaMusical.tsx`
- La animación de cada tarjeta vuelve a quedar habilitada cuando sale del área observada.
- Al entrar de nuevo, la interferencia se reproduce otra vez, sin importar si el desplazamiento fue hacia arriba o hacia abajo.
- El ruido global reinicia su animación incluso cuando las entradas ocurren en intervalos cortos.

## Rendimiento en pantallas táctiles

- `src/components/jp/AnimacionesJP.tsx`
  - Los dispositivos táctiles utilizan el perfil de movimiento bajo desde el primer render.
  - No se monta el sistema de transformaciones y seguimiento de scroll en ese perfil.
  - Se omite el muestreo continuo de cuadros en equipos táctiles.
- `src/components/jp/ChispasClick.tsx`
  - Se evita crear partículas de clic en pantallas táctiles.
- `src/styles.css`
  - Se reduce el desenfoque de superficies Liquid Glass.
  - Se ocultan las capas ambientales duplicadas, partículas y capas de onda secundarias en móvil.
  - Se simplifica la animación de interferencia y se eliminan filtros costosos de imagen.

## Validación pendiente

El entorno de trabajo no incluye `node_modules`, por lo que no fue posible ejecutar el build, ESLint ni Vitest. Se requiere instalar las dependencias del proyecto y validar en navegador real, especialmente Safari iOS y Chrome Android, antes de publicar.

---

## Ajuste responsive del formulario de contratación

## Problema observado
En pantallas móviles, los selectores se construían como una fila flex sin salto, con opciones de ancho mínimo basado en su contenido. Eso hacía que varias opciones y textos superaran el ancho disponible del fieldset y quedaran recortados.

## Cambios
- Los selectores ahora usan una cuadrícula adaptable y las opciones pueden ocupar varias filas.
- En móviles se usan dos columnas; en pantallas muy estrechas (360 px o menos), una columna.
- Las etiquetas y tarifas pueden partir línea, evitando que nombres largos fuercen el ancho de la tarjeta.
- Se aplican límites de ancho y `box-sizing` a los controles y descendientes del formulario.
- Los pasos de contratación conservan su desplazamiento horizontal, ahora con una barra de desplazamiento discreta visible como pista de que hay más pasos.
- Se refuerza el ajuste de textos largos del presupuesto y del aviso de confirmación.
- Se conservan los valores, la lógica de selección, validaciones, tarifas y envío de solicitudes.

## Validación pendiente
No se ejecutaron build, lint ni pruebas automatizadas porque el proyecto no tiene instaladas las dependencias (`node_modules`) en este entorno. Se recomienda validar en anchos de 320, 360, 390 y 430 px, además de escritorio.

---

## Cambios en tarifas de contratación

- Se agruparon las categorías que comparten el mismo valor en seis opciones visuales: Discoteca / Bar ($200.000 COP), Evento privado / Cumpleaños ($150.000 COP), Evento empresarial / Comunitario ($300.000 COP), Cundinamarca ($450.000 COP), Nacional ($600.000 COP) y Festival (por propuesta).
- Se añadió/confirmó la tarifa Nacional de $600.000 COP, conservando la nota de transporte, alojamiento y viáticos.
- Se consolidó la tarifa empresarial y comunitaria en una sola entrada de $300.000 COP.
- El selector guarda la categoría agrupada y el cálculo presupuestal utiliza la tarifa correspondiente.

No se ejecutó build ni pruebas automatizadas en este entorno. Revisar en staging antes de publicar.

---

## Solicitudes directo a WhatsApp + Administrador

## Qué hace ahora

1. El cliente llena el formulario de **contratación** o el de **contacto** y lo envía.
2. La solicitud se **guarda en la base de datos** (nunca se pierde).
3. El sistema **envía el resumen completo a tu WhatsApp** (+57 350 225 0669) con el botón de responder al cliente.
   - Si el envío automático está configurado, el cliente ve "JP recibió tu solicitud".
   - Si no lo está (o falla), al cliente le aparece el botón **Enviar a JP por WhatsApp** con todo el texto escrito: lo envía él.
4. Todo queda guardado en el **Administrador**, dentro de la misma página.

Se eliminó el correo en todo el sitio: ya no hay campo de correo, ni botón `mailto`, ni aviso por email.

## Activar los avisos automáticos (elige UNA opción)

Los secretos se cargan en Lovable (Secrets), nunca en el código.

**Opción A · CallMeBot (gratis, uso personal, la más simple)**
1. Activa el bot desde tu WhatsApp siguiendo las instrucciones de callmebot.com ("Get API key").
2. Guarda la `apikey` que te envía como secreto `CALLMEBOT_APIKEY`.

**Opción B · WhatsApp Cloud API de Meta (oficial, requiere cuenta de empresa)**
- Secretos: `WHATSAPP_TOKEN` y `WHATSAPP_PHONE_NUMBER_ID`.
- Meta solo permite texto libre si tú escribiste a ese número en las últimas 24 h. Para recibir siempre, crea una plantilla aprobada con **una variable** en el cuerpo y guarda su nombre en `WHATSAPP_TEMPLATE_NAME` (idioma en `WHATSAPP_TEMPLATE_LANG`, por defecto `es`).

Sin ninguna de las dos, el sistema funciona igual con el botón de WhatsApp del cliente. El Administrador muestra si el aviso automático está **activo** o **no configurado**.

## Administrador (llave maestra)

- Abre con el enlace discreto **Administrador** del pie de página, o agregando `#admin` a la dirección.
- Pide la **llave maestra**: el secreto `JP_MASTER_KEY` (mínimo 10 caracteres). Sin ese secreto el panel permanece cerrado.
- Seguridad: la llave nunca está en el código; la sesión es un token firmado que dura 8 horas y se borra al cerrar la pestaña; 5 intentos fallidos bloquean la IP 15 minutos; cambiar la llave cierra todas las sesiones.
- Qué puedes hacer: ver contrataciones y mensajes, filtrar por estado (nuevo, contactado, confirmado, descartado), cambiar el estado, **escribir al cliente** por WhatsApp con un saludo ya redactado, **reenviar a tu WhatsApp** las solicitudes cuyo aviso no salió, y eliminar.

## Base de datos (acción requerida)

Aplica `supabase/migrations/20261215090000_admin_and_whatsapp.sql` (agrega estado, aviso enviado, presupuesto y WhatsApp; el correo deja de ser obligatorio). Según `AGENTS.md`, la base la gestiona Lovable. Mensaje sugerido para Lovable:

> Aplica la migración `supabase/migrations/20261215090000_admin_and_whatsapp.sql` y regenera `src/integrations/supabase/types.ts`.

Hasta aplicarla, las solicitudes nuevas no se podrán guardar.

## Otras correcciones incluidas

- Presupuesto: ahora se calcula también en el servidor (no se confía en el navegador) y se guarda. Duraciones de 5 y 6 horas calculadas con la regla del 50% por hora extra; "Más de 6 horas" se cotiza con JP.
- Formulario de contratación con campo trampa anti-bots (como el de contacto) y tipo/duración validados.
- Peso de `public/`: de 13 MB a 1,5 MB. Los originales pesados y sin uso quedaron en `originales/` (fuera del sitio publicado). La firma del formulario usa `webp`.
- Ya no se descarga automáticamente un `.txt` al enviar.
- Aviso de hidratación de React en la animación corregido.
- Lint con 0 errores (formato Prettier aplicado), 29 pruebas, `tsc` y build en verde.
- Política de datos actualizada sin correo.

## Pendiente del propietario

- **TikTok**: falta el enlace correcto de la cuenta.
- Probar un envío real de WhatsApp tras cargar el secreto, y revisar el formulario en un celular físico.
