# 10 Ejercicios Prácticos de CSS para Aprender Diseño Web

---

## EJERCICIO 1: Tu Primera Tarjeta de Perfil
**Dificultad:** ⭐ Principiante
**Conceptos:** Selectores básicos, colores, fuentes, modelo de caja

### Enunciado
Crea una tarjeta de perfil personal con la siguiente estructura:
- Una foto de perfil (puedes usar una imagen de placeholder)
- Tu nombre
- Una pequeña descripción (máximo 50 palabras)
- Tu curso/especialidad

### Instrucciones Paso a Paso

**Paso 1:** Crea un archivo `index.html` con esta estructura:
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mi Tarjeta de Perfil</title>
    <link rel="stylesheet" href="estilos.css">
<script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/piwik-eforma.js"></script><link rel="stylesheet" type="text/css" href="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.css"/><script  type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.js"></script><script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies-html.js"></script></head>
<body>
    <div class="tarjeta">
        <img src="https://via.placeholder.com/150" alt="Foto de perfil" class="foto">
        <h1>Tu Nombre</h1>
        <p class="descripcion">Escribe aquí una descripción breve sobre ti</p>
        <p class="especialidad">Tu Curso/Especialidad</p>
    </div>
</body>
</html>
```

**Paso 2:** Crea un archivo `estilos.css` y añade estos estilos:
```css
/* Selector universal para resetear márgenes */
* {
    margin: 0;
    padding: 0;
}

/* Estilo del body */
body {
    background-color: #f5f5f5;
    font-family: Arial, sans-serif;
    padding: 20px;
}

/* Estilo de la tarjeta */
.tarjeta {
    background-color: white;
    width: 300px;
    padding: 30px;
    margin: 0 auto;
    border: 2px solid #ddd;
    border-radius: 10px;
    text-align: center;
}

/* Estilo de la foto */
.foto {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    margin-bottom: 20px;
    border: 3px solid #667eea;
}

/* Estilo del nombre (h1) */
h1 {
    color: #333;
    font-size: 24px;
    margin-bottom: 15px;
}

/* Estilo de la descripción */
.descripcion {
    color: #666;
    font-size: 14px;
    margin-bottom: 10px;
    line-height: 1.5;
}

/* Estilo de la especialidad */
.especialidad {
    color: #667eea;
    font-weight: bold;
    font-size: 14px;
}
```

**Paso 3:** Personaliza:
- Cambia los colores según tu gusto
- Ajusta el `font-size` para que te guste el tamaño del texto
- Modifica el `padding` y `margin` si quieres más o menos espacio

### ¿Qué aprendiste?
- ✅ Selectores de tipo, clase e ID
- ✅ Propiedades color y background-color
- ✅ Modelo de caja (margin, padding, border)
- ✅ font-family y font-size
- ✅ border-radius

---

## EJERCICIO 2: Blog Post Card
**Dificultad:** ⭐⭐ Fácil
**Conceptos:** Display (block e inline), selectors de descendientes, sombras, transiciones simples

### Enunciado
Crea una tarjeta de artículo de blog profesional que incluya:
- Imagen de portada
- Categoría (con fondo de color)
- Título del artículo
- Fecha de publicación
- Autor
- Botón "Leer más"

### Instrucciones

**Estructura HTML (`index.html`):**
```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blog Post Card</title>
    <link rel="stylesheet" href="estilos.css">
</head>
<body>
    <div class="blog-card">
        <img src="https://via.placeholder.com/400x200" alt="Portada" class="blog-imagen">
        
        <div class="blog-contenido">
            <span class="categoria">Tecnología</span>
            <h2>Introducción a CSS: Comenzando tu viaje en el diseño web</h2>
            
            <div class="blog-meta">
                <p class="fecha">15 de Octubre, 2024</p>
                <p class="autor">Por Juan García</p>
            </div>
            
            <p class="blog-texto">Lorem ipsum dolor sit amet, consectetur adipiscing elit. Breve descripción del artículo...</p>
            
            <button class="btn-leer">Leer más →</button>
        </div>
    </div>
</body>
</html>
```

**Estilos CSS (`estilos.css`):**

Sigue estas instrucciones para crear el CSS:

1. **Reset global:** Quita márgenes y padding con el selector universal `*`

2. **Body:** 
   - Background color: un gris claro (`#eeeeee`)
   - font-family: cualquier fuente sin serif
   - Padding: 20px

3. **`.blog-card`:**
   - Width: 500px
   - Margin: 0 auto (para centrar)
   - Background: blanco
   - border-radius: 8px
   - box-shadow: `0 4px 12px rgba(0, 0, 0, 0.1)` (sombra suave)
   - Overflow: hidden (para que la imagen respete el border-radius)

4. **`.blog-imagen`:**
   - Display: block
   - Width: 100%
   - Height: auto

5. **`.blog-contenido`:**
   - Padding: 25px

6. **`.categoria`:**
   - Display: inline-block
   - Background: #667eea
   - Color: white
   - Padding: 5px 12px
   - border-radius: 20px
   - font-size: 12px
   - Margin-bottom: 15px

7. **`h2`:**
   - font-size: 22px
   - Color: #333
   - Margin-bottom: 15px

8. **`.blog-meta`:**
   - Display: block
   - Border-bottom: 1px solid #eee
   - Padding-bottom: 10px
   - Margin-bottom: 15px

9. **`.fecha` y `.autor`:**
   - font-size: 12px
   - Color: #999
   - Display: inline
   - Margin-right: 20px

10. **`.blog-texto`:**
    - font-size: 14px
    - Color: #666
    - line-height: 1.6
    - Margin: 15px 0

11. **`.btn-leer`:**
    - Display: inline-block
    - Background: #667eea
    - Color: white
    - Padding: 10px 25px
    - border: none
    - border-radius: 5px
    - Cursor: pointer
    - font-weight: bold

### ¿Qué aprendiste?
- ✅ Display: block e inline-block
- ✅ Selectores de descendientes
- ✅ Box-shadow para profundidad
- ✅ Overflow para controlar overflow de contenido
- ✅ Estados de botones

---

## EJERCICIO 3: Barra de Navegación Horizontal
**Dificultad:** ⭐⭐ Fácil
**Conceptos:** Display inline-block, selectores múltiples, hover effects, text-decoration

### Enunciado
Crea una barra de navegación horizontal profesional con:
- Logo/nombre de sitio a la izquierda
- Menú de navegación (5 enlaces)
- Cada enlace debe cambiar de color al pasar el ratón
- Fondo oscuro y texto claro

### Instrucciones

Crea una navegación donde:
- El contenedor principal tenga fondo oscuro (#2c3e50)
- Los enlaces sean blancos por defecto
- Al hacer hover en un enlace, se ponga el color #667eea
- Usa `display: inline-block` para los enlaces
- El logo debe estar separado visualmente
- Aplica `text-decoration: none` a los enlaces
- Añade padding y margin adecuado

**Requisito especial:** Usa múltiples selectores (con coma) para aplicar el mismo `text-decoration: none` a `h1` y `a`

### ¿Qué aprendiste?
- ✅ Display inline-block para menús horizontales
- ✅ Selectores múltiples (comas)
- ✅ Estados hover
- ✅ text-decoration y text-transform
- ✅ Transiciones simples

---

## EJERCICIO 4: Galería de 4 Imágenes (2x2)
**Dificultad:** ⭐⭐⭐ Medio
**Conceptos:** float, clearfix, box-sizing, porcentajes, margin collapsing

### Enunciado
Crea una galería de 4 imágenes en una cuadrícula 2x2:
- Cada imagen debe ser 45% del ancho del contenedor
- Separación de 10px entre imágenes (arriba, abajo, izquierda, derecha)
- Las imágenes deben estar dentro de tarjetas con sombra
- Al pasar el ratón, la sombra debe aumentar
- Responsive: en pantallas pequeñas (menos de 600px), mostrar 1 columna

### Instrucciones

**Puntos clave:**
1. Usa `float: left` para las tarjetas de imagen
2. Usa `box-sizing: border-box` para que el ancho incluya padding
3. Aplica `margin: 5px` a las tarjetas
4. Necesitarás un **clearfix** (añade un elemento `::after` con `clear: both`)
5. Las imágenes dentro deben ser `width: 100%` y `height: auto`
6. Usa media queries para cambiar a 1 columna en móviles

**Desafío:** Los márgenes de los elementos flotantes pueden comportarse extraño. Investiga qué es el "margin collapsing" y cómo evitarlo.

### ¿Qué aprendiste?
- ✅ Float y clearfix
- ✅ box-sizing: border-box
- ✅ Porcentajes en layouts
- ✅ Media queries básicas
- ✅ Overflow: auto como alternativa

---

## EJERCICIO 5: Landing Page Mini (Sección Hero + Características)
**Dificultad:** ⭐⭐⭐ Medio
**Conceptos:** Múltiples secciones, text-align: center, gradientes, fuentes externas de Google Fonts

### Enunciado
Crea una mini landing page con:
- Sección hero (portada) con imagen de fondo, título, subtítulo y botón
- Sección de 3 características con iconos (puedes usar emojis)
- Footer simple
- Utiliza fuentes de Google Fonts (al menos 2 diferentes)
- Aplica gradientes de color en algunas áreas

### Requisitos específicos:
- Importa 2 fuentes de Google Fonts (ejemplo: Roboto para body, Playfair Display para títulos)
- La sección hero debe tener una imagen de fondo que no se repita
- Usa `background-size: cover` y `background-position: center`
- Las 3 características deben estar en línea una al lado de la otra
- Cada característica tiene: emoji, título, descripción
- Footer con texto centrado y fondo oscuro

### ¿Qué aprendiste?
- ✅ Google Fonts y @import
- ✅ Propiedades de background (image, size, position, repeat)
- ✅ Gradientes CSS
- ✅ Múltiples secciones en una página
- ✅ Layouts con display inline-block y text-align
- ✅ Jerarquía visual con font-weight

---

## EJERCICIO 6: Formulario Estilizado
**Dificultad:** ⭐⭐⭐⭐ Intermedio-Alto
**Conceptos:** Form styling avanzado, focus states, pseudo-elementos, transiciones, validación visual

### Enunciado
Crea un formulario profesional con:
- 5 campos (nombre, email, teléfono, asunto, mensaje)
- Cada input tiene una etiqueta (label) encima
- Los campos tienen borde fino y padding interno
- Al hacer focus en un input, cambia el color del borde a azul y aparece una sombra
- El botón "Enviar" tiene efecto hover (escala ligeramente)
- Validación visual: si un campo está vacío y lo dejas, muestra error (borde rojo)
- Campo de mensaje (textarea) debe ser más alto que los inputs normales

### Requisitos técnicos:
- Usa el selector `:focus` para los estados focus
- Usa el selector `:invalid` o `::placeholder` (bonus)
- Aplica `transition` a los cambios de color y escala
- El formulario debe estar centrado y tener ancho máximo de 500px
- Usa `line-height: 1.6` para mejor legibilidad

### Desafío bonus:
- Añade validación real en HTML5 (atributos `required`, `type="email"`, etc.)
- Cuando se valida correctamente, el borde es verde

### ¿Qué aprendiste?
- ✅ Estilos de form inputs
- ✅ Pseudo-clases `:focus`, `:hover`
- ✅ Transitions
- ✅ Validación HTML5 básica
- ✅ Layouts centrados
- ✅ Diferencia entre input y textarea

---

## EJERCICIO 7: Cartas de Equipo (3 Personas)
**Dificultad:** ⭐⭐⭐⭐ Intermedio-Alto
**Conceptos:** Overlay en imágenes, opacity, transform scale, z-index, display flex basics, posicionamiento

### Enunciado
Crea una sección "Nuestro Equipo" con 3 tarjetas de personas:
- Cada tarjeta tiene foto, nombre, cargo y descripción
- Cuando haces hover sobre la foto, aparece una capa oscura (overlay) con un color leve
- Dentro del overlay, aparece el texto "Ver perfil" (usa opacity para revelarlo)
- La tarjeta completa tiene sombra, y al hacer hover la sombra aumenta
- Las 3 tarjetas están lado a lado usando `display: inline-block`

### Requisitos técnicos:
- Usa posicionamiento relativo/absoluto para el overlay
- La foto debe estar en `position: relative`
- El overlay debe estar en `position: absolute` con `width: 100%` y `height: 100%`
- Usa `opacity: 0` por defecto y `opacity: 0.7` en hover
- Aplica `background-color: rgba(0, 0, 0, 0.5)` al overlay
- Transiciones suaves con `transition: all 0.3s ease`
- El texto "Ver perfil" debe estar centrado en el overlay

### Desafío bonus:
- Añade un pequeño ícono SVG o emoji dentro del overlay
- Usa `transform: scale(1.05)` en hover para agrandar ligeramente la tarjeta

### ¿Qué aprendiste?
- ✅ Posicionamiento absoluto y relativo
- ✅ Overlay técnicas
- ✅ Opacity y transiciones
- ✅ Z-index para capas
- ✅ Transform básico (scale)

---

## EJERCICIO 8: Showcase de Productos (Precio y Carrito)
**Dificultad:** ⭐⭐⭐⭐ Intermedio-Alto
**Conceptos:** Display avanzado, negativos margins, decoración de texto, posicionamiento creativo, múltiples pseudo-clases

### Enunciado
Crea una tarjeta de producto con:
- Imagen del producto (con etiqueta "En Stock" o "Agotado" en la esquina superior derecha)
- Nombre del producto
- Descripción breve
- Precio tachado (precio anterior) y precio actual en rojo
- Botón "Añadir al carrito"
- Una fila de 5 estrellas (★ ★ ★ ★ ½)
- Número de reseñas
- Stock disponible (número)

### Requisitos técnicos:
- Usa `position: absolute` para la etiqueta de "En Stock"
- Usa `text-decoration: line-through` para el precio tachado
- La etiqueta de stock debe estar en la esquina con `top: 10px` y `right: 10px`
- Crea un pequeño badge con `display: inline-block` para las estrellas
- El precio actual debe ser más grande y en color rojo (#e74c3c)
- El botón tiene un ícono (emoji de carrito 🛒)

### Desafío bonus:
- El precio anterior es más pequeño y gris
- Usa `::before` en el botón para añadir el emoji sin HTML
- Cuando haces hover en el botón, cambia a "Añadido al carrito"

### ¿Qué aprendiste?
- ✅ Posicionamiento creativo
- ✅ text-decoration avanzado
- ✅ Pseudo-elementos ::before y ::after
- ✅ Content CSS para añadir contenido
- ✅ Badge patterns

---

## EJERCICIO 9: Timeline Vertical (5 Eventos)
**Dificultad:** ⭐⭐⭐⭐⭐ Avanzado
**Conceptos:** Display block/inline-block, padding creativo, bordes creativos, ::before, ::after, posicionamiento preciso

### Enunciado
Crea un timeline vertical que muestre una historia (ej: Historia de la web, pasos de un proyecto, etc.):
- 5 eventos en una línea vertical central
- Cada evento alterna lado izquierdo y derecho
- A la izquierda de la línea, eventos con fondo azul
- A la derecha, eventos con fondo verde
- Una línea vertical conecta todos los eventos
- Cada evento tiene fecha, título y descripción
- Los eventos tienen círculos (puntos) conectados a la línea

### Requisitos técnicos:
- La línea central es un pseudo-elemento (`::before` o `::after`)
- Cada "punto" es un círculo con `border-radius: 50%`
- Usa `display: inline-block` y `width: 45%` para alternar
- Los eventos alternan `margin-right: auto` y `margin-left: auto`
- La línea central debe tener altura 100% del contenedor
- Cada evento tiene padding y border-radius para verse como una tarjeta
- Usa colores contrastantes para izquierda y derecha

### Desafío bonus:
- Haz que los eventos se animen cuando entran en pantalla (usa `opacity` y transformaciones)
- Añade iconos (emojis) como "puntos" del timeline

### ¿Qué aprendiste?
- ✅ Pseudo-elementos para líneas decorativas
- ✅ Display y posicionamiento avanzado
- ✅ Alternancia de estilos
- ✅ Margin creativo para layouts
- ✅ Geometría CSS (círculos, líneas)

---

## EJERCICIO 10: Portfolio Completo (Desktop)
**Dificultad:** ⭐⭐⭐⭐⭐ Muy Avanzado
**Conceptos:** Todo lo anterior integrado, responsive basic, múltiples secciones, jerarquía visual compleja

### Enunciado
Crea un portfolio profesional de diseñador/desarrollador con:
- **Header/Navegación:** Logo a la izquierda, menú horizontal a la derecha (que actualmente no hace nada)
- **Sección Hero:** Fondo gradiente, título grande, subtítulo, botón CTA
- **Sobre Mí:** Párrafo y lista de 3-4 habilidades con iconos
- **Galería de Proyectos:** 6 proyectos en 2 filas x 3 columnas (usa float o inline-block)
  - Cada proyecto tiene: imagen, nombre, categoría, botón "Ver proyecto"
  - Efecto hover en la imagen (oscurecimiento + overlay)
- **Servicios:** 4 servicios en una fila con iconos y descripción
- **Footer:** Enlaces de redes sociales, copyright, info de contacto

### Requisitos técnicos:
- Archivo HTML bien estructurado con `<header>`, `<section>`, `<footer>`, etc.
- Archivo CSS separado y organizado (agrupa selectores por sección)
- Mínimo 3 archivos: index.html, estilos.css, y (bonus) un archivo reset.css
- Usa variables CSS para colores (`:root { --color-primary: ... }`)
- Transiciones suaves en todos los hover
- Media query para mobile (mostrar contenido en 1 columna)
- Todos los colores, fuentes y espaciado deben ser coherentes

### Desafío bonus:
- Crea un archivo `reset.css` separado que importas en el CSS
- Usa `::before` o `::after` para decoraciones visuales
- Implementa un "sticky header" (header que se queda arriba al scroll) usando `position: sticky`
- Añade efecto de "fadeIn" a los elementos cuando carga la página
- Crea una sección de testimonios con 3 citas estilizadas

### ¿Qué aprendiste?
- ✅ Arquitectura de archivos CSS profesional
- ✅ Integración de todos los conceptos anteriores
- ✅ Responsive design básico
- ✅ Variables CSS
- ✅ Jerarquía visual y diseño
- ✅ HTML semántico
- ✅ Organización y mantenibilidad de CSS

---

## Recursos Útiles

### Herramientas para placeholder
- Imágenes: https://via.placeholder.com/400x300
- Colores: https://colorhexa.com/ o https://coolors.co/
- Fuentes: https://fonts.google.com/

### Calculadoras
- Box model: Abre DevTools y inspecciona elementos
- Conversión px a rem: divide entre 16

### Validadores
- HTML: https://validator.w3.org/
- CSS: https://jigsaw.w3.org/css-validator/

### Inspiración
- Dribbble: https://dribbble.com/
- Codepen: https://codepen.io/
- Behance: https://www.behance.net/

---

## Consejos Finales

1. **Empieza por la estructura HTML:** Dale semanticidad antes de estilizar
2. **Prueba en DevTools:** Abre F12 y experimenta con propiedades en el navegador
3. **Sé consistente:** Define colores, tamaños y espaciado ANTES de empezar
4. **No copies y peques:** Escribe TODO el código manualmente para aprender
5. **Móbil primero:** Empieza diseñando para móvil y sube a desktop
6. **Practica inline-block antes de Flexbox:** Los fundamentos son importantes