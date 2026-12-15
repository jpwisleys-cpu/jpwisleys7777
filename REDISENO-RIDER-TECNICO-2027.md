# Rediseño del Rider Técnico — JP WISLEYS 2027

## Alcance

Se modificó únicamente la sección `RIDER TÉCNICO` de la página. No se alteraron las tarifas ni las demás secciones.

## Experiencia

- Presentación inicial compacta con el título `RIDER TÉCNICO`, `TEMPORADA 2027`, descripción y tres requerimientos esenciales.
- Las especificaciones completas permanecen cerradas por defecto.
- Un solo botón alterna entre `VER REQUERIMIENTOS TÉCNICOS` y `OCULTAR REQUERIMIENTOS`.
- Despliegue animado Liquid Glass, indicador de flecha, `aria-expanded`, `aria-controls`, `aria-hidden`, soporte de `prefers-reduced-motion` y prevención de anclaje brusco del scroll.
- Tarjetas fotográficas con proporción controlada (`object-fit: contain`) y ampliación en diálogo.
- Diseño adaptable: cuadrícula de 2 columnas en móvil y más columnas en pantallas amplias.

## Modelos preservados

**Controladoras y sistemas (14):** DDJ-FLX4, DDJ-400, DDJ-800, DDJ-1000, DDJ-SB, DDJ-SB2, DDJ-SB3, DDJ-RR, XDJ-XZ, DDJ-RX, DDJ-XP1, DDJ-RB, DDJ-RZ y XDJ-AZ.

**Reproductores (2):** CDJ-2000 Nexus y CDJ-3000.

Se corrigieron únicamente dos nombres mal escritos en el archivo anterior: `DDJ-XZ` → `XDJ-XZ` y `DDJ-AZ` → `XDJ-AZ`. No se sustituyó ninguno por otro modelo. Las denominaciones corregidas corresponden a los nombres de producto publicados por Pioneer DJ/AlphaTheta.

## Categorías conservadas

A. Consolas y controladoras compatibles.
B. Reproductores profesionales.
C. Cabina de retorno para el DJ.
D. Computador (solo si es necesario), con Rekordbox y VirtualDJ.
E. Visuales y conexiones.
F. Lista de verificación y contacto por WhatsApp.

Se conservaron el texto existente sobre sonido profesional, mínimo dos refuerzos estéreo, sistema de bajos, computador opcional y visuales/conexiones habilitados y funcionales.

## Procedencia de fotografías

Las fotografías se cargan desde las URLs de los fabricantes o distribuidores que publican las imágenes de producto. Se usan imágenes identificadas por modelo; no se generan renders ni ilustraciones genéricas.

- DDJ-FLX4: Pioneer DJ — https://www.pioneerdj.com/product-images/556/d067d24e-28a0-42d1-ac50-5cf2392f755e/ddj-flx4_1.png
- DDJ-400: https://images.microcms-assets.io/assets/3b9e29ce734e49babfedb3f8d1e728e3/279dabc47e6244a590786f090958c70e/D4175A36-155F-46B6-BF15-57CC92322556.png
- DDJ-800: https://muzikussu.com/pioneer-dj-ddj-800-2-kanal-rekordbox-controller-519-17-B.webp
- DDJ-1000: https://digitaldjgear.com/wp-content/uploads/2022/03/1305675.jpg
- DDJ-SB: Pioneer DJ — https://www.pioneerdj.com/product-images/737/03cd35dc-6ca2-4462-850a-eb4d4f8bc4c7/ddj-sb_1.png
- DDJ-SB2: https://d1aeri3ty3izns.cloudfront.net/media/14/145921/1200/preview.jpg
- DDJ-SB3: https://www.pitbullaudio.com/media/catalog/product/p/i/pio-ddj-sb3-11.jpg
- DDJ-RR: https://vintageking.com/media/catalog/product/p/i/pioneer-ddj-rr-1.jpg
- XDJ-XZ: https://vietmusic.vn/cdn/shop/files/dj-controller-pioneer-dj-xdjxz-all-in-one-viet-music-2.jpg?v=1694312057
- DDJ-RX: Pioneer DJ — https://www.pioneerdj.com/-/media/pioneerdj/images/products/controller/ddj-rx/black/ddj-rx-front_angle-black.png?h=400&hash=2D920564904904F90755BA58AA4AACF8&w=500
- DDJ-XP1: https://www.mh-friends.com/cgibin/img/1087083_2.jpg
- DDJ-RB: https://x5music.vtexassets.com/arquivos/ids/181459/CONTROLADOR-PIONEER-DDJ-RBREKORDBOX.jpg?v=636942246272100000
- DDJ-RZ: https://images.musicstore.de/images/1280/pioneer-dj-ddj-rz-rekordbox-controlador-dj_1_DJE0005877-000.jpg
- XDJ-AZ: https://www.perfectcircuit.com/media/catalog/product/cache/03a2eb1bf90f8f063037025367d57dc8/A/l/AlphaTheta_XDJ-AZ_01.jpg
- CDJ-2000 Nexus: https://i0.wp.com/adamch.com/wp/wp-content/uploads/2017/03/2000-nexus-1024x915.jpg?resize=880%2C786&ssl=1
- CDJ-3000: https://www.prosoundgear.com/wp-content/uploads/2020/09/CDJ-3000-3.jpg

Fotografías complementarias de cabina, monitores, refuerzo estéreo, subwoofers, computador y visuales se documentan directamente en `src/components/jp/Comercial.tsx`.

## Verificación

- Transpilación sintáctica TypeScript/TSX de los archivos modificados: correcta.
- La compilación completa y los tests de Vitest no se ejecutaron porque las dependencias del proyecto no estaban instaladas en el entorno.
- Las fotografías son URLs externas: la web necesitará conexión a Internet para cargarlas. El uso y disponibilidad futura de cada URL depende del fabricante/distribuidor que la aloja.
