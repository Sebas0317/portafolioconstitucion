<div align="center">

# Portafolio Académico — Constitución Política de Colombia

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?logo=vercel&logoColor=white)](https://portafoliosandovaljuancons.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-Semantic-E34F26?logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-Custom_Properties-1572B6?logo=css3&logoColor=white)](css/style.css)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla_ES6+-F7DF1E?logo=javascript&logoColor=black)](js/layout.js)
[![License: MIT](https://img.shields.io/badge/License-MIT-10b981.svg)](LICENSE)

**Sitio web interactivo sin dependencias para el curso de *Constitución Política de Colombia* — Universidad del Tolima (IDEAD, Ingeniería de Sistemas).**

**[Ver Sitio en Vivo](https://portafoliosandovaljuancons.vercel.app)** · [Características](#-características) · [Estructura](#-estructura-del-proyecto) · [Uso Local](#-uso-local)

</div>

---

## 📖 Descripción

Portafolio digital construido con **HTML5, CSS3 y JavaScript puro (sin frameworks ni paso de compilación)** para organizar y presentar las unidades temáticas, preguntas generadoras y cápsulas informativas del curso de Constitución Política de Colombia.

El contenido académico vive en archivos de texto plano (`content/*.txt`) con formato ligero tipo Markdown, permitiendo actualizar textos sin tocar el código HTML ni JS.

---

## ✨ Características

- **Tema claro / oscuro** con detección de preferencia del sistema y persistencia en `localStorage`.
- **Diseño responsive** con navegación móvil dedicada, grids fluidos y cero dependencias externas de CSS.
- **Tabla de contenidos automática (TOC)** generada desde los encabezados del contenido con resaltado de sección activa.
- **Barra de progreso de lectura** fija en la parte superior de los artículos.
- **Enlaces de anclaje (`#`)** en cada sección para compartir enlaces directos.
- **Lightbox interactivo** para visualizar imágenes de las unidades en pantalla completa.
- **Animaciones *scroll reveal*** usando `IntersectionObserver` y botón flotante para volver arriba.

---

## 📂 Estructura del Proyecto

```text
portafolioconstitucion/
├── index.html                    # Página de inicio (hero, artículos destacados y "Sabías que...")
├── preguntas-generadoras.html    # Preguntas generadoras con TOC y barra de progreso
├── temas-unidad.html             # Catálogo de unidades temáticas
├── unidad.html                   # Detalle individual por unidad (?u=1..5)
├── assets/                       # Imágenes de portada y recursos gráficos
├── content/                      # Contenido desacoplado en texto plano
│   ├── preguntas_generadoras.txt
│   ├── sabias.txt
│   └── temas_tutoria.txt
├── css/
│   └── style.css                 # Sistema de diseño responsive con variables CSS
├── js/
│   ├── layout.js                 # Sidebar, footer, navegación móvil, scroll reveal y lightbox
│   ├── theme.js                  # Selector de tema claro/oscuro
│   ├── home.js                   # Renderizado de portada y cápsulas "Sabías que..."
│   ├── preguntas.js              # Parser de preguntas generadoras y TOC
│   ├── temas-unidad.js           # Tarjetas de unidades temáticas
│   └── unidad.js                 # Vista de detalle por unidad
├── LICENSE
└── README.md
```

---

## 🚀 Uso Local

No requiere instalación de paquetes ni build. Sirve el directorio con cualquier servidor estático local (necesario para las llamadas `fetch` a `content/*.txt`):

```bash
git clone https://github.com/Sebas0317/portafolioconstitucion.git
cd portafolioconstitucion

npx serve .
# o con Python:
python -m http.server 8080
```

---

## 🛠️ Stack Tecnológico

- **HTML5:** Estructura semántica multipágina
- **CSS3:** Custom Properties (temas), Grid, Flexbox y `content-visibility`
- **JavaScript (ES6+):** `fetch`, `async/await`, `IntersectionObserver`, `MutationObserver` y `localStorage`
- **Tipografía:** Google Fonts (*Inter*) con carga no bloqueante
- **Despliegue:** [Vercel](https://portafoliosandovaljuancons.vercel.app)

---

## 👨‍💻 Autor y Licencia

**Juan Sebastián Sandoval** ([@Sebas0317](https://github.com/Sebas0317)) — Bogotá, Colombia.  
Distribuido bajo la [Licencia MIT](LICENSE).
