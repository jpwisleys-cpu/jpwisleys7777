# Auditoría técnica y actualización de tarifas 2027 — JP WISLEYS

## Alcance

Se revisó el código fuente entregado en `jpwisleys-tarifas-billetes.zip`. La aplicación está construida con TanStack Start, React 19 y TypeScript; usa Supabase para solicitudes y administración, y funciones de servidor para persistencia y notificaciones por WhatsApp.

El README del proyecto identifica Lovable como plataforma de desarrollo y publica `https://jpwisleys.lovable.app` como URL de la aplicación. La inspección directa del sitio publicado no fue posible desde el entorno de revisión, por lo que las conclusiones visuales se basan en el código y los estilos entregados.

## Cambios realizados

### Colección financiera

- Se reorganizaron las piezas en cinco billetes (01–05) y dos tarjetas conceptuales Black Gold (06–07).
- Los cinco billetes conservan sus tarifas centralizadas en `src/lib/datos-jp.ts`:
  - Eventos privados: $150.000 COP.
  - Discotecas y bares: $200.000 COP.
  - Eventos empresariales y comunitarios: $300.000 COP.
  - Cundinamarca: $450.000 COP.
  - Eventos nacionales: $600.000 COP.
- La tarjeta 06 representa festivales y eventos masivos, por propuesta.
- La tarjeta 07 representa hora adicional, 50%.
- Se reutilizan el retrato original de JP WISLEYS, el logotipo oficial y la firma existente. No se generan ni sustituyen retratos.
- Se eliminaron los anillos gráficos que podían confundirse con el emblema de Mastercard. Las tarjetas son piezas visuales de colección y no se presentan como medios de pago.
- Los identificadores de los chips SVG son únicos para evitar colisiones entre las dos tarjetas.

### Responsive y animación

- En móvil, las piezas se distribuyen en una columna.
- Desde 768 px, la colección usa dos columnas.
- Se conserva el formato horizontal de billetes y tarjetas, con proporción bancaria para Black Gold.
- Se mantienen las animaciones existentes de entrada, reflejo, cinta de seguridad, selección y profundidad, junto con la preferencia de movimiento reducido.

### Integración con contratación

- Los cinco billetes y la tarjeta de festivales reutilizan los tipos de evento que ya reconoce el formulario.
- La tarjeta de hora adicional no inventa un nuevo tipo de evento ni altera el esquema de base de datos. Al seleccionarla, el formulario muestra un aviso que identifica el servicio y explica que el 50% se calcula sobre la contratación inicial; el cliente debe seleccionar también el evento base.
- Se conserva el formulario y el flujo de contratación existente.

### Condiciones

- Se conserva el arreglo `CONDICIONES` de `src/lib/datos-jp.ts` sin modificar sus cláusulas.
- El documento de condiciones cambia a una presentación oscura con bordes metálicos, manteniendo el anticipo y el saldo del 50%.

### Configuración

- Se añadió `SUPABASE_SERVICE_ROLE_KEY` a `.env.example` como secreto exclusivamente de servidor. No se añadió ningún valor real ni se expuso al cliente.

## Hallazgos técnicos del proyecto

### Arquitectura identificada

- Aplicación de una sola página en `src/routes/index.tsx`.
- Secciones renderizadas en orden: portada, artista, música, propuesta musical, tarifas, contratación, rider, contacto y redes.
- Persistencia de solicitudes mediante funciones de servidor y cliente Supabase con clave service-role.
- Tablas con RLS activado y sin políticas públicas; las escrituras y lecturas administrativas se realizan desde el servidor.
- Panel administrativo protegido por token HMAC y llave maestra.
- Notificaciones por WhatsApp mediante CallMeBot o WhatsApp Cloud API, con alternativa de envío manual.

### Puntos que requieren comprobación en el entorno publicado

1. Configurar `SUPABASE_URL` y `SUPABASE_SERVICE_ROLE_KEY` en los secretos del despliegue. La clave service-role nunca debe llevar prefijo `VITE_` ni enviarse al navegador.
2. Confirmar que las cuatro migraciones SQL incluidas se hayan aplicado en el proyecto Supabase conectado.
3. Configurar `JP_MASTER_KEY` con al menos 10 caracteres.
4. Configurar uno de los proveedores de WhatsApp si se desea notificación automática.
5. La limitación de intentos del panel administrativo se guarda en memoria por instancia; es una protección de mejor esfuerzo y no un rate limit distribuido.
6. La detección de IP usa `cf-connecting-ip` y, como alternativa, `x-forwarded-for`. La confianza en ese segundo encabezado depende de que el proxy de despliegue lo sobrescriba correctamente.

## Validación ejecutada

- Se transpilaron sintácticamente 108 archivos TypeScript/TSX: cero diagnósticos de sintaxis.
- Se verificó la presencia de cinco definiciones de billete y dos instancias Black Gold.
- Se verificó que el retrato, el logotipo y la firma siguen referenciando los recursos originales del proyecto.
- Se actualizó la prueba de renderizado de tarifas para esperar cinco billetes y dos tarjetas.

## Validación pendiente

No fue posible ejecutar `npm run build`, `npm run lint` ni `npm test`: el archivo entregado no incluía `node_modules` y la instalación de dependencias con npm agotó el tiempo disponible. La transpilación sintáctica no sustituye una comprobación de tipos, compilación, pruebas automatizadas ni revisión visual real en navegador.

Antes de publicar, ejecutar en el entorno del proyecto:

```bash
npm install
npm run build
npm run lint
npm test
```

Después, revisar la sección en escritorio y en móvil, seleccionar cada una de las siete piezas y confirmar que la navegación y la preselección del formulario funcionan como se espera.


## Actualización visual posterior: retratos ilustrados
La colección de cinco billetes ahora utiliza retratos vectoriales ilustrados de Pablo Escobar y Tony Montana en medallones. Se retiró la fotografía de JP WISLEYS y el logotipo de los billetes; se conserva la firma artística. La paleta de billetes se cambió a verdes monetarios y papel marfil. Se agregaron stickers originales de magnate, moneda y bolsa de dinero, sin logotipos ni reproducciones exactas de personajes de Monopoly/Tío Rico. Los precios, nombres de servicio, descripciones, tarjetas Black Gold, condiciones y evento de selección permanecen enlazados a los datos existentes.
