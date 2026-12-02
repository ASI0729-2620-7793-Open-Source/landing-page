# Nubi · Landing page

Landing page de **Nubi**, un producto de Macally para acompañar a niños y adolescentes neurodivergentes y a sus cuidadores durante episodios de desregulación.

Es un sitio estático: HTML, CSS y JavaScript sin frameworks ni paso de compilación. El idioma predeterminado es **inglés (en_US)** y también está disponible **español latinoamericano (es_419)** mediante el selector EN / ES.

**Web Application**

- Web application: https://nubi-frontend-7793.web.app
- Create an account: https://nubi-frontend-7793.web.app/registro
- Sign in: https://nubi-frontend-7793.web.app/ingresar

**Otros enlaces**

- Sitio publicado: https://asi0729-2620-7793-open-source.github.io/landing-page/
- Informe del proyecto: https://github.com/ASI0729-2620-7793-Open-Source/Macally
- API documentation (Swagger UI): https://nubi-platform-backend.onrender.com/swagger-ui/index.html

## Estructura

```
docs/                       # Carpeta publicada en GitHub Pages
├── index.html              # Página principal
├── styles.css              # Estilos de todas las páginas
├── terms.html              # Términos de uso, privacidad y accesibilidad
├── contacto.html           # Página de contacto (entra desde el botón del footer)
├── i18n.js                 # Selector de idioma (en / es-419)
├── main.js                 # Menú móvil, rutas de los call-to-action y cabecera sticky
├── app.js                  # Manejo del formulario de contacto
├── i18n/
│   ├── en.json             # Textos en inglés (idioma predeterminado)
│   └── es.json             # Textos en español latinoamericano
├── images/                 # Logos, ilustraciones y fotos del equipo
└── videos/                 # Video About the Team
```

## Cómo verla

Los textos traducidos se cargan con `fetch`, así que para probar el selector de idioma hay que servir la carpeta `docs` por HTTP:

```bash
npx http-server docs -p 8080
```

Si se abre `docs/index.html` directamente con doble clic, la página se muestra en inglés y el botón ES no carga las traducciones.

## Secciones

| Sección | `id` | Enlazada desde |
|---|---|---|
| Hero | `inicio` | Logo, enlace "Skip to main content" |
| Perfil personalizado | `perfil` | Menú, footer |
| Modo SOS | `sos` | Menú, footer |
| Estímulos de autorregulación | `autocuidado` | Menú, footer |
| Tablero de pictogramas (CAA) | `comunicacion` | Menú, footer |
| Seguimiento para cuidadores | `apoyo` | Menú, footer |
| Planes (Standard, Premium, Instituciones) | `planes` | Menú, botones, footer |
| Preguntas frecuentes | `faq` | Menú móvil, botones, footer |
| Equipo | `equipo` | Footer |

Las secciones "El problema", "Cómo funciona", testimonios, beneficios y la llamada a la acción no tienen `id` porque nada enlaza a ellas.

**Contacto.** La sección "We are here to support you" ya no vive en `index.html`: todo su contenido (datos de contacto, redes sociales y formulario) se mudó a **`contacto.html`** y desde el home se entra con el botón pequeño **Contact** del footer, con el enlace del menú móvil y con el botón "Contact the team" de los planes Instituciones.

## Navegación

- **Cabecera sticky.** `.nav` usa `position: sticky; top: 0` para que el menú acompañe al usuario al hacer scroll. `main.js` agrega la clase `is-stuck` a partir de 24 px de desplazamiento: reduce el logo y agrega una sombra. Se respeta `prefers-reduced-motion` porque solo se alternan clases.
- **`overflow-x: clip`.** El contenedor `.page` usa `overflow-x: clip` en lugar de `overflow: hidden`: recorta igual el contenido que sobresale por los lados, pero no crea un contenedor de scroll y por eso no rompe `position: sticky`.
- **Anclajes.** `main section[id] { scroll-margin-top: 132px }` evita que los destinos del menú (`#perfil`, `#sos`, etc.) queden debajo de la cabecera fija.

## API documentation

El backend publica su documentación de API con **springdoc-openapi** (Swagger UI). Ambos endpoints fueron verificados (HTTP 200):

| Recurso | URL |
|---|---|
| Swagger UI | https://nubi-platform-backend.onrender.com/swagger-ui/index.html |
| Spec OpenAPI 3 (JSON) | https://nubi-platform-backend.onrender.com/v3/api-docs |

- **Título:** Nubi Platform API · **versión:** `v1.0.0`
- **Servidor:** `https://nubi-platform-backend.onrender.com` · rutas bajo `/api/v1`
- **Tags / dominios:** Authentication, Communication Board, Pictogram Selections, Mood Check-ins, Visual Routine, SOS Sessions, Calm Sessions, Calming Resources, Action Guides, Recommendations, Drawings (≈75 rutas)
- **Código:** `Nubi.Platform.Backend` → `src/main/java/com/acme/nubi/platform/shared/infrastructure/documentation/openapi/configuration/OpenApiConfiguration.java`
- El enlace aparece en el footer del sitio, dentro de la columna **Footer documents**.

## Footer documents

Así se llama la columna del footer que agrupa los documentos del sitio, con sus enlaces:

| Documento | Enlace |
|---|---|
| Help center (FAQ) | https://asi0729-2620-7793-open-source.github.io/landing-page/#faq |
| Terms of use | https://asi0729-2620-7793-open-source.github.io/landing-page/terms.html#terms |
| Privacy policy | https://asi0729-2620-7793-open-source.github.io/landing-page/terms.html#privacy |
| Accessibility statement | https://asi0729-2620-7793-open-source.github.io/landing-page/terms.html#accessibility |
| API documentation | https://nubi-platform-backend.onrender.com/swagger-ui/index.html |

## Related repositories

| Repositorio | Contenido |
|---|---|
| [landing-page](https://github.com/ASI0729-2620-7793-Open-Source/landing-page) (este) | Landing page estática en HTML, CSS y JavaScript |
| [Nubi.Platform.Backend](https://github.com/ASI0729-2620-7793-Open-Source/Nubi.Platform.Backend) | API REST en Java (Spring Boot) documentada con springdoc-openapi / Swagger |
| [Nubi---Frontend](https://github.com/ASI0729-2620-7793-Open-Source/Nubi---Frontend) | Web Application de Nubi (TypeScript) |
| [Macally](https://github.com/ASI0729-2620-7793-Open-Source/Macally) | Informe del proyecto |

## Internacionalización y accesibilidad

- Cada texto traducible lleva `data-i18n="clave"`; los atributos (`alt`, `aria-label`, `content`) usan `data-i18n-<atributo>`. Para agregar o cambiar un texto se edita la misma clave en `i18n/en.json` y `i18n/es.json`.
- Incluye enlace "Skip to main content", navegación por teclado, indicador de foco visible, atributos ARIA (`aria-label`, `aria-expanded`, `aria-pressed`), preguntas frecuentes con `<details>` y respeto a `prefers-reduced-motion`.
- La columna **Footer documents** del footer enlaza `#faq`, `terms.html#terms`, `#privacy` y `#accessibility`, además de la API documentation.

## Personalización

**Colores.** Están definidos como variables CSS al inicio de `styles.css`:

```css
--dark:  #00373E;   /* texto y fondos oscuros */
--mint:  #4CCBBB;   /* acento principal */
--peach: #F9E6D0;   /* hero y tarjetas cálidas */
--cream: #FDF7F1;   /* paneles y formulario */
--page:  #F7F6F4;   /* fondo de la página */
--yellow: #EFC01D;  /* plan Standard y etiqueta "Most popular" */
--pink:   #F39CAC;  /* plan Instituciones */
```

**Tipografía.** Bricolage Grotesque (Design System, sección 4.1.1 del informe), cargada desde Google Fonts. Sin conexión cae a la fuente del sistema (`system-ui`).

**Textos y precios.** Se editan en `i18n/en.json` y `i18n/es.json` (y en `index.html` para el texto inglés inicial). El plan Standard cuesta `S/ 9.99 / month` y el Premium `S/ 29.90 / month`.

**Equipo.** Cada integrante es un bloque `<article class="member">` dentro de `#equipo`. Para cambiar una foto, reemplaza el archivo en `images/` o ajusta el `src`.
**Iconos.** Son SVG inline definidos una sola vez en el bloque `<svg>` al inicio del `<body>` y reutilizados con `<use href="#i-...">`.

## Diseño responsive

El diseño base está pensado para **1440 px** de ancho, con contenido máximo de 1440 px centrado. Puntos de quiebre:

- **≤ 1180 px:** las tarjetas pasan a una columna, el equipo a 3 columnas y el menú de secciones se reemplaza por un botón de menú.
- **≤ 820 px:** el equipo pasa a 2 columnas, los planes, testimonios y preguntas frecuentes se apilan, y "Log in" / "Get started" pasan al menú desplegable.

Se verificó la ausencia de desbordamiento horizontal a 375, 1100 y 1440 px.

## Créditos

Diseño original en Figma. Ilustraciones y fotos proporcionadas por el equipo Macally (estudiantes de Ingeniería de Software de la UPC).
