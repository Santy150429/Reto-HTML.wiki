# Obleas La Casita · Documentación Técnica

Sitio web accesible, semántico y responsivo para el negocio local **Obleas La Casita**, desarrollado como proyecto integrador de HTML y CSS.

 1. El proyecto
- **Negocio:** Obleas La Casita.
- **Público objetivo:** Familias, jóvenes y residentes locales de Bucaramanga interesados en obleas artesanales y postres tradicionales.
- **Necesidad del cliente:** Un sitio web dinámico, accesible y optimizado para dispositivos móviles (360px), que permita a los clientes consultar el menú de obleas, conocer la tabla de precios, ver horarios de atención, ubicar el local en el mapa y realizar pedidos en línea.

 2. Estructura
Organización de archivos dentro del repositorio:

Reto1.html/
├── index.html
├── pedidos.html
├── README.md
├── css/
│   └── styles.css
├── imagenes/
│   ├── logo.jpg
│   ├── image.png
│   ├── oblea-amor-eterno.jpg
│   └── oblea-idilio.jpg
└── capturas/
    ├── desktop-index.png
    ├── mobile-index.png
    ├── desktop-pedidos.png
    └── mobile-pedidos.png

 Elección de etiquetas semánticas:
- `<header>`: Encabezado principal que agrupa la identidad corporativa (`.logo-contenedor`) y la barra de navegación.
- `<nav>`: Contiene los enlaces a las diferentes secciones y páginas del sitio.
- `<main>`: Delimita el contenido único y principal de cada documento.
- `<section>`: Estructura bloques temáticos como `#productos`, `#info`, `#opiniones`, `#ubicacion` y `#formulario`.
- `<article>`: Utilizado para las tarjetas de producto (`.tarjeta`), representando elementos independientes e interactivos.
- `<footer>`: Cierre de la página con derechos reservados y enlaces a redes sociales.

 3. Sistema visual
Variables declaradas en `:root` dentro de `css/styles.css`:

:root {
    --primario: #8b4513;  /* Marrón cálido / tono arequipe */
    --acento: #d2691e;    /* Naranja caramelo para botones y destacados */
    --fondo: #fff8dc;     /* Crema suave tipo galleta de oblea */
    --gris: #faebd7;      /* Tono alternativo para secciones de contraste */
    --texto: #333333;     /* Gris oscuro para óptima legibilidad */
    --blanco: #ffffff;    /* Blanco para tarjetas y contenedores */
    --fuente: system-ui, -apple-system, sans-serif;
}

Justificación: La paleta cromática utiliza tonos crema, caramelo y marrón que representan los ingredientes tradicionales de la oblea (galleta crujiente, arequipe y dulce). Las tipografías del sistema garantizan una carga inmediata en cualquier dispositivo.

 4. Especificidad
Análisis de conflictos dentro de la hoja de estilos:

 Conflicto 1: Estilo del botón en el menú de navegación
- **Reglas que compiten:**
  1. `nav a` → Especificidad: `(0, 0, 2)`
  2. `.btn-nav` → Especificidad: `(0, 1, 0)`
- **Resultado:** Gana `.btn-nav` por tener mayor especificidad (1 clase frente a 2 etiquetas).

 Conflicto 2: Título dentro de las tarjetas
- **Reglas que compiten:**
  1. `article h3` → Especificidad: `(0, 0, 2)`
  2. `.tarjeta h3` → Especificidad: `(0, 1, 1)`
- **Resultado:** Aplica `.tarjeta h3` por incluir una clase en la regla CSS.

 Conflicto 3: Color del enlace del Footer
- **Reglas que compiten:**
  1. `a` → Especificidad: `(0, 0, 1)`
  2. `footer a` → Especificidad: `(0, 0, 2)`
- **Resultado:** Aplica la regla `footer a` por especificidad y posición en la cascada.

 5. Herencia
- **Propiedad heredada:** `font-family` y `color` declarados en el `body`. Párrafos, listas y títulos heredan estas propiedades sin necesidad de repetirlas.
- **Propiedad NO heredada:** `border` y `padding`. Los bordes aplicados a la tarjeta (`.tarjeta`) no afectan ni se heredan a sus elementos internos como `<h3>` o `<p>`.

 6. Modelo de cajas
Cálculo de dimensiones en componentes:
Para `.tarjeta`:
- `width`: 100% de su contenedor
- `padding`: `1rem` (16px a cada lado)
- `border`: `1px` sólido
- `box-sizing`: `border-box`
Gracias a `box-sizing: border-box`, el ancho final abarca el contenido, el relleno y el borde, previniendo el desbordamiento en pantallas móviles.

 7. Selectores
Uso de pseudoclases y pseudo-elementos:
- `tbody tr:nth-child(even)`: Aplica un color de fondo alternado a las filas pares de la tabla de precios.
- `li::marker`: Personaliza el color de los puntos e indicadores de las listas.

 8. Responsive
Manejo de maquetación adaptable:
- Con `@media (min-width: 600px)` los contenedores Flexbox pasan de disposición en columna (`flex-direction: column`) a filas horizontales (`flex-direction: row`).
- Con `@media (max-width: 360px)` se ajusta la escala del texto y los espacios en navegación para evitar el desplazamiento horizontal.

 9. Problemas y soluciones
1. **Problema:** En dispositivos pequeños la tabla de precios generaba desplazamiento horizontal no deseado en toda la pantalla.
   - **Solución:** Se envolvió la tabla en un `<div class="contenedor-tabla">` con `overflow-x: auto;`, permitiendo que solo la tabla sea desplazable de forma fluida.
2. **Problema:** La imagen del logo o las rutas de imágenes no cargaban si el nombre de los archivos no coincidía con las rutas escritas en HTML.
   - **Solución:** Se renombraron y organizaron los archivos dentro de la carpeta `imagenes/` (ej. `logo.jpg`) y se actualizaron las referencias en el HTML.

 10. Capturas
- **Escritorio `index.html`:** `capturas/desktop-index.png`
- **Móvil (360px) `index.html`:** `capturas/mobile-index.png`
- **Escritorio `pedidos.html`:** `capturas/desktop-pedidos.png`
- **Móvil (360px) `pedidos.html`:** `capturas/mobile-pedidos.png`## 