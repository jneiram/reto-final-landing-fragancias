# chzzsio_fragancias: landing page de fragancias

Reto final de la semana 04 (Frontend Foundations) del bootcamp Desarrollo Web Fullstack. Es una landing page para **chzzsio_fragancias**, una perfumería ficticia, hecha solo con HTML y CSS.

La estructura sigue el diseño **Digital Bank landing page** de [Frontend Mentor](https://www.frontendmentor.io): encabezado, sección principal, sección de beneficios, tarjetas y pie de página. El tema, los textos, los colores y los íconos son propios.

![Vista previa de la landing page de chzzsio_fragancias](./preview.jpg)

## Enlaces

- Repositorio: [github.com/jneiram/reto-final-landing-fragancias](https://github.com/jneiram/reto-final-landing-fragancias)
- Sitio publicado: [fancy-vacherin-c3839c.netlify.app](https://fancy-vacherin-c3839c.netlify.app)

## Secciones

| Bloque | Etiqueta | Contenido |
|---|---|---|
| Encabezado | `header` + `nav` | Nombre de la marca, menú de 5 enlaces y botón "Comprar ahora". En celular el menú se abre con un botón hamburguesa. |
| Principal | `section.hero` | Título (`h1`), texto y botón, centrados sobre un fondo con degradados azules. |
| Beneficios | `section.features` | "¿Por qué elegir chzzsio_fragancias?" con 4 beneficios e íconos. |
| Productos | `section.products` | 4 fragancias destacadas en tarjetas (`article`) con foto, marca, notas y precio en soles: Creed Aventus, Armaf Club de Nuit Intense Man, Ralph Lauren Polo Blue y Givenchy Gentleman. |
| Pie de página | `footer` | Nombre de la marca, 3 enlaces (Nosotros, Contacto y Política de privacidad) y botón "Comprar ahora". |

## Lo que demuestra

- **Estructura semántica:** `header`, `nav`, `main`, `section`, `article` y `footer`. Hay un solo `h1` y los títulos siguen el orden `h1 → h2 → h3`.
- **Colores y tipografías:** variables CSS en `:root` con una familia de azules (azul marino para títulos y footer, y un degradado de azul a azul petróleo en los botones) y dos fuentes de Google Fonts, Playfair Display para títulos y Public Sans para textos.
- **Flexbox y Grid:** Flexbox para el hero, las tarjetas, el nombre de la marca y el footer en celular, y CSS Grid para el header y el footer en desktop y para las columnas de beneficios y productos.
- **Responsive (mobile first):** media queries en `576px`, `768px` y `992px`. Se probó desde 320px hasta 1920px sin desplazamiento horizontal.
- **Accesibilidad:**
  - `alt` descriptivo en las imágenes con contenido y `alt=""` en las decorativas.
  - `aria-label` en el botón del menú y en los dos `nav`.
  - Enlace "Saltar al contenido" y contorno visible con `:focus-visible`.
  - Colores con contraste suficiente.
- **Estados interactivos:** todos los enlaces y botones cambian con `:hover` y `:focus-visible`, y los cambios se suavizan con `transition`.
- **Clases con BEM:** por ejemplo `hero__title`, `card__link` o `logo--light`.

## Decisiones técnicas

**Menú móvil sin JavaScript.** El botón hamburguesa usa el atributo HTML `popover`. Sin una línea de JavaScript, abre y cierra el menú, lo cierra con `Esc` o con clic afuera, y avisa a los lectores de pantalla si está abierto:

```html
<button popovertarget="menu">…</button>
<nav id="menu" popover>…</nav>
```

En desktop el mismo `<nav>` siempre está visible: dentro de la media query se anulan los estilos del popover. El ícono cambia de hamburguesa a X con el selector `:has()`:

```css
.header:has(.nav:popover-open) .header__icon-close { display: block; }
```

**Logo hecho solo con texto.** La marca no usa imagen: el nombre se divide en tres `span` con estilos distintos. "chzzsio" va en Playfair Display cursiva y negrita, el guion bajo en el color de acento y "fragancias" en Public Sans pequeña, en mayúsculas y espaciada:

```html
<a class="logo" href="#inicio">
  <span class="logo__name">chzzsio</span><span class="logo__mark">_</span><span class="logo__tag">fragancias</span>
</a>
```

El tamaño usa `clamp()` (de 20px en celular a 28px en desktop) para que el nombre entre al lado del botón del menú incluso en 320px. En el footer se usa la variante `logo--light`.

**Íconos propios en SVG.** Los íconos de beneficios y el favicon son archivos SVG creados para este proyecto, así que pesan poco, se ven nítidos en cualquier pantalla y no dependen de sitios externos. El fondo del hero no usa imágenes: son dos `radial-gradient` azules hechos con CSS.

**Fotos de producto.** Las fotos de las tarjetas se prepararon con el mismo formato: 1020 × 800 px (proporción 51:40, el doble del tamaño en pantalla para que se vean nítidas), producto centrado sobre el azul muy claro del sitio (`--color-gray-100`) y JPG optimizado de 20 a 52 KB.

**Tarjetas clickeables.** El `::after` del enlace del título cubre toda la tarjeta (`position: absolute; inset: 0`), así que se puede hacer clic en cualquier parte de ella.

## Estructura de archivos

```
reto-final-landing-fragancias/
├── index.html
├── css/
│   └── styles.css
├── images/        → íconos y favicon (SVG) y fotos de productos (JPG)
├── preview.jpg    → captura para este README
└── README.md
```

## Cómo publicarla

1. Crea un repositorio en GitHub y sube esta carpeta, con commits a medida que avances.
2. Entra a [Netlify Drop](https://app.netlify.com/drop) y arrastra la carpeta completa del proyecto.
3. Abre la URL que te da Netlify y revisa que carguen las imágenes y las fuentes.
4. Agrega ambas URLs en la sección **Enlaces** de este README.

## Créditos de las imágenes

Las fotos de producto son de las tiendas [Adore Beauty](https://www.adorebeauty.com.au) (Aventus, Polo Blue y Gentleman) y [Nahdi Online](https://www.nahdionline.com) (Club de Nuit Intense Man). Los nombres, frascos y logos pertenecen a Creed, Armaf, Ralph Lauren y Givenchy. Se usan solo con fines educativos en este proyecto del bootcamp.

## Autor

- Nombre: Julber Neira Marin
- GitHub: [@jneiram](https://github.com/jneiram)
