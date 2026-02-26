# Ejercicios Prácticos de Media Queries (Mobile First)

## 📋 Instrucciones Generales

- **Enfoque:** Mobile First (diseñar primero para móvil y luego ampliar)
- **Prohibido usar:** `display: flex` y `display: grid`
- **Obligatorio:** Importar fuentes desde Google Fonts

---

## 🎯 Ejercicio 1: Tarjeta de Perfil Personal

### Enunciado:

Crea una tarjeta de perfil personal que muestre una foto, nombre, profesión y descripción. La tarjeta debe adaptarse a diferentes tamaños de pantalla.

### Requisitos:

**Contenido HTML:**

- Una imagen de perfil (usa `https://via.placeholder.com/150` como foto)
- Un título con tu nombre
- Un subtítulo con tu profesión
- Un párrafo de descripción (3-4 líneas)
- Un botón de "Contactar"

**Estilos CSS a aplicar:**

**Mobile (base - hasta 767px):**

- Fuente: Importar "Roboto" y "Poppins" de Google Fonts
- Nombre: Poppins, 24px, color #2c3e50
- Profesión: Roboto, 16px, color #7f8c8d
- Imagen: 120px x 120px, completamente redonda, centrada
- Fondo de la tarjeta: gradiente `linear-gradient(135deg, #667eea 0%, #764ba2 100%)`
- Padding general: 20px
- Texto centrado
- Botón: fondo #e74c3c, texto blanco, padding 10px 25px, bordes redondeados (25px)
- Hover en botón: fondo #c0392b, cursor pointer

**Tablet (768px - 991px):**

- Imagen: 150px x 150px
- Nombre: 28px
- Profesión: 18px
- Padding general: 30px
- Ancho máximo de la tarjeta: 500px, centrada

**Desktop (992px en adelante):**

- Imagen: 180px x 180px
- Nombre: 32px
- Profesión: 20px
- Padding general: 40px
- Ancho máximo de la tarjeta: 600px
- Botón: padding 12px 35px

---

## 🎯 Ejercicio 2: Galería de Productos

### Enunciado:

Diseña una galería de 6 productos (cajas con imagen, nombre y precio) que cambie su distribución según el tamaño de pantalla.

### Requisitos:

**Contenido HTML:**

- 6 tarjetas de producto, cada una con:
  - Imagen del producto (usa `https://via.placeholder.com/200`)
  - Nombre del producto
  - Precio (con símbolo €)

**Estilos CSS a aplicar:**

**Mobile (base - hasta 767px):**

- Fuente: Importar "Montserrat" de Google Fonts
- Productos apilados verticalmente (uno debajo del otro)
- Cada tarjeta: 
  - Ancho: 90% del contenedor
  - Margen inferior: 20px
  - Padding: 15px
  - Fondo: blanco
  - Bordes redondeados: 15px
  - Sombra: `box-shadow: 0 4px 6px rgba(0,0,0,0.1)`
- Imagen: ancho 100%, border-radius 10px en la parte superior
- Nombre: Montserrat, 18px, bold, color #34495e
- Precio: 20px, bold, color #27ae60
- Hover en tarjeta: sombra aumenta a `box-shadow: 0 8px 12px rgba(0,0,0,0.2)`, transición suave

**Tablet (768px - 991px):**

- Productos en 2 columnas (usa `width: 48%` y `display: inline-block`)
- Margen entre productos: ajustar para que queden dos por fila
- Nombre: 20px
- Precio: 22px

**Desktop (992px en adelante):**

- Productos en 3 columnas (usa `width: 31%`)
- Padding de tarjeta: 20px
- Nombre: 22px
- Precio: 24px

**Extra:** Cuerpo de la página con fondo: `linear-gradient(to bottom, #f5f7fa 0%, #c3cfe2 100%)`

---

## 🎯 Ejercicio 3: Menú de Navegación Responsive

### Enunciado:

Crea un menú de navegación horizontal que en móvil se vea vertical y tenga un estilo diferente en cada tamaño de pantalla.

### Requisitos:

**Contenido HTML:**

- Un `<nav>` con el nombre del sitio (logo/título)
- Una lista `<ul>` con 5 enlaces: Inicio, Servicios, Portfolio, Blog, Contacto

**Estilos CSS a aplicar:**

**Mobile (base - hasta 767px):**

- Fuente: Importar "Raleway" y "Open Sans" de Google Fonts
- Fondo del nav: `linear-gradient(to right, #11998e 0%, #38ef7d 100%)`
- Logo: Raleway, 24px, color blanco, padding 15px
- Enlaces verticales (uno debajo del otro):
  - Open Sans, 16px
  - Color: blanco
  - Padding: 12px 20px
  - Fondo semitransparente al hacer hover: `rgba(255,255,255,0.2)`
  - Border-radius en hover: 8px
  - Transición suave (0.3s)
- Sin viñetas en la lista
- Texto centrado

**Tablet (768px - 991px):**

- Logo y menú en la misma línea:
  - Logo: float left
  - Enlaces: float right, horizontales (display: inline-block)
- Enlaces: 
  - Padding: 15px 15px
  - Margen: 0 5px
  - Font-size: 17px
- Nav con padding: 10px 20px

**Desktop (992px en adelante):**

- Logo: 28px
- Enlaces: 
  - Padding: 18px 25px
  - Font-size: 18px
  - Margen: 0 8px
- Hover: fondo `rgba(255,255,255,0.3)`, border-radius: 10px
- Nav con padding: 15px 40px

---

## 📝 Consejos para la Realización

1. **Empieza siempre por el HTML** de cada ejercicio

2. **Aplica primero los estilos mobile** (sin media queries)

3. **Luego añade los media queries** con `min-width` para tablet y desktop

4. **Recuerda el viewport** en el `<head>`: 
   
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```

5. **Prueba constantemente** redimensionando el navegador

6. **Usa transiciones** en los hover para efectos más suaves: `transition: all 0.3s ease`

---

## ✅ Criterios de Evaluación

- ✓ Código limpio y bien organizado
- ✓ Mobile First correctamente aplicado
- ✓ Media queries funcionando en los breakpoints indicados
- ✓ Fuentes importadas de Google Fonts
- ✓ Efectos hover implementados
- ✓ Gradientes aplicados correctamente
- ✓ Border-radius en elementos indicados

¡Mucha suerte! 🚀