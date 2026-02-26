### El Modelo de Objetos del Documento (DOM) y su Manipulación

#### 1. Introducción Técnica

El **DOM (Document Object Model)** es, sin duda, el concepto más importante cuando hablamos de desarrollo web dinámico. No es parte de JavaScript en sí, sino una **API (Interfaz de Programación de Aplicaciones)** que los navegadores proporcionan.

Imagina que el código HTML que escribes es el plano de una casa. Cuando el navegador carga ese plano, construye la casa real. Esa "casa real" que vive en la memoria del navegador es el DOM.

El DOM representa el documento HTML como una estructura de árbol jerárquica. Cada etiqueta, cada atributo y cada trozo de texto en tu HTML se convierte en un **Nodo** (un objeto) en este árbol.

**Utilidad en el mercado laboral:** Sin el DOM, JavaScript no serviría de mucho en el front-end. Es el puente que permite a JavaScript "ver", "tocar" y "modificar" el HTML y el CSS en tiempo real después de que la página ha cargado. Todo lo que ves que cambia en una página sin recargar (un menú que se abre, un formulario que valida errores, un "modo oscuro" que se activa) es gracias a la manipulación del DOM.

#### 2. Diagramas Conceptuales: El Árbol DOM

Para entender el DOM, debemos visualizarlo como un árbol invertido, donde la raíz es el objeto principal y todo lo demás desciende de él.

Considera este HTML simple:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Mi Página</title>
  <script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/piwik-eforma.js"></script><link rel="stylesheet" type="text/css" href="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.css"/><script  type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.js"></script><script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies-html.js"></script></head>
  <body>
    <h1>Hola Mundo</h1>
    <p>Un párrafo de texto.</p>
  </body>
</html>
```

El navegador interpreta esto y crea la siguiente estructura de objetos en memoria:

```mermaid
graph TD
    Window["Window (La ventana del navegador)"] --> Document["Document (El punto de entrada al contenido)"]
    Document --> HTML["html (Elemento raíz)"]
    HTML --> Head["head (Elemento)"]
    HTML --> Body["body (Elemento)"]
    Head --> Title["title (Elemento)"]
    Title --> TextTitle["#text: 'Mi Página'"]
    Body --> H1["h1 (Elemento)"]
    Body --> P["p (Elemento)"]
    H1 --> TextH1["#text: 'Hola Mundo'"]
    P --> TextP["#text: 'Un párrafo de texto.'"]

    style Window fill:#f9f,stroke:#333,stroke-width:2px
    style Document fill:#ccf,stroke:#333,stroke-width:2px
    style TextTitle fill:#ff9,stroke:none
    style TextH1 fill:#ff9,stroke:none
    style TextP fill:#ff9,stroke:none
```

* **Window:** Es el objeto global, representa la ventana del navegador.
* **Document:** Es el "dueño" de todo el contenido HTML. Es nuestro punto de partida principal en JS.
* **Elementos:** Las etiquetas HTML (`html`, `body`, `h1`).
* **Nodos de Texto:** El contenido real dentro de las etiquetas (los cuadros amarillos en el diagrama). ¡Ojo! El texto dentro de un `<h1>` es un nodo hijo de ese `<h1>`.

#### 3. Sintaxis y Reglas: Acceso y Manipulación

Para trabajar con el DOM, seguimos un proceso de dos pasos:

1. **Seleccionar** el/los elemento/s que queremos cambiar.
2. **Manipular** ese elemento (cambiar contenido, estilo, atributos).

##### 3.1. Selección de Elementos (Métodos Modernos)

Hoy en día, priorizamos `querySelector` y `querySelectorAll` por su flexibilidad, ya que usan selectores CSS.

```javascript
// --- Suponemos el siguiente HTML ---
// <h1 id="titulo-principal" class="rojo">Bienvenido</h1>
// <p class="texto-intro">Párrafo 1</p>
// <p class="texto-intro">Párrafo 2</p>
// -----------------------------------

// 1. Seleccionar UN elemento único (el primero que encuentre)
// Usamos sintaxis de selectores CSS (# para ID, . para clase)

// Por ID (la forma más rápida si tiene ID)
const tituloPorId = document.getElementById('titulo-principal');

// Por selector CSS (muy flexible)
const tituloConQuery = document.querySelector('#titulo-principal');
const primerParrafo = document.querySelector('.texto-intro'); // Solo selecciona el primero


// 2. Seleccionar MÚLTIPLES elementos
// Retorna una NodeList (parecido a un array, pero no idéntico)

const todosLosParrafos = document.querySelectorAll('.texto-intro');

// Para manipular varios, debemos iterar (usando forEach, por ejemplo)
todosLosParrafos.forEach(parrafo => {
    console.log("He encontrado un párrafo:", parrafo);
});
```

##### 3.2. Manipulación de Contenido

¿Cómo cambiamos lo que dice una etiqueta?

```javascript
const titulo = document.querySelector('#titulo-principal');

// OPCIÓN A: textContent (Recomendada para texto plano)
// Es seguro y rápido. Ignora cualquier etiqueta HTML que intentes meter.
titulo.textContent = "Nuevo Título de la Página";

// OPCIÓN B: innerHTML (Usar con precaución)
// Interpreta el texto como HTML.
// ¡CUIDADO! Si insertas contenido que viene de un usuario, esto abre una brecha de seguridad (ataques XSS).
titulo.innerHTML = "Nuevo Título con <em>énfasis</em> HTML";
```

##### 3.3. Manipulación de Estilos (CSS)

Podemos modificar los estilos en línea del elemento.

```javascript
const titulo = document.querySelector('#titulo-principal');

// Accedemos a la propiedad .style
// IMPORTANTE: Las propiedades CSS con guiones (background-color) se convierten a camelCase (backgroundColor)
titulo.style.color = 'blue';
titulo.style.backgroundColor = '#f0f0f0';
titulo.style.fontSize = '2rem';
titulo.style.border = '2px solid black';
```

##### 3.4. Manipulación de Clases y Atributos

Es mucho mejor práctica manipular clases CSS que estilos individuales en línea.

```javascript
const parrafo = document.querySelector('.texto-intro');
const imagen = document.querySelector('img'); // Suponiendo que hay una imagen

// 1. Gestión de CLASES (classList - ¡La forma moderna!)
parrafo.classList.add('destacado');    // Añade la clase 'destacado'
parrafo.classList.remove('rojo');      // Elimina la clase 'rojo'
parrafo.classList.toggle('oculto');    // Si la tiene, la quita; si no, la pone.

// 2. Gestión de ATRIBUTOS generales (src, href, id, etc.)
// Obtener valor
const rutaImagen = imagen.getAttribute('src');
console.log(rutaImagen);

// Establecer valor
imagen.setAttribute('src', 'nueva-imagen.jpg');
imagen.setAttribute('alt', 'Descripción actualizada');

// Eliminar atributo
imagen.removeAttribute('hidden');
```

#### 4. Errores Comunes: ¡Cuidado con...!

1. **Ejecutar JS antes de que el HTML exista:** Si pones tu `<script>` en el `<head>` sin el atributo `defer`, JavaScript intentará buscar elementos (`document.querySelector...`) que el navegador aún no ha leído.
* *Solución:* Pon el `<script>` justo antes del cierre de `</body>` o usa `<script defer src="...">` en el head.
2. **Confundir `NodeList` con un Array:** `querySelectorAll` devuelve una `NodeList`. Aunque tiene `.forEach()`, no tiene métodos como `.map()`, `.filter()` o `.reduce()` directamente. Si los necesitas, convierte la NodeList a Array: `Array.from(miNodeList)`.
3. **Abuso de `innerHTML`:** Usarlo para todo es lento y peligroso si el contenido no es de confianza. Prefiere `textContent` para texto y `createElement`/`appendChild` (que veremos más adelante) para crear estructuras complejas.
4. **Errores tipográficos en propiedades CSS:** Escribir `elemento.style.background-color` en lugar de `backgroundColor`. JavaScript no entiende los guiones en nombres de propiedades.

#### 5. Tabla de Referencia: Métodos Clave del DOM

| Categoría     | Método / Propiedad                     | Descripción Breve                                                        |
| ------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| **Selección** | `document.getElementById('id')`        | Selecciona un elemento por su ID único. Rápido.                          |
|               | `document.querySelector('css')`        | Selecciona el **primer** elemento que coincida con el selector CSS.      |
|               | `document.querySelectorAll('css')`     | Selecciona **todos** los elementos que coincidan. Devuelve una NodeList. |
| **Contenido** | `elemento.textContent = 'txt'`         | Obtiene o establece el texto plano dentro de un nodo. Seguro.            |
|               | `elemento.innerHTML = 'html'`          | Obtiene o establece el contenido HTML (parsea etiquetas).                |
| **Estilos**   | `elemento.style.propiedadJs = 'valor'` | Modifica los estilos en línea (usar camelCase).                          |
| **Clases**    | `elemento.classList.add('clase')`      | Añade una clase CSS sin borrar las existentes.                           |
|               | `elemento.classList.remove('clase')`   | Elimina una clase específica.                                            |
|               | `elemento.classList.toggle('clase')`   | Alterna una clase (activar/desactivar).                                  |
| **Atributos** | `elemento.getAttribute('attr')`        | Obtiene el valor de un atributo HTML (ej. src, href).                    |
|               | `elemento.setAttribute('attr', 'val')` | Establece el valor de un atributo.                                       |

---

---

### Eventos en JavaScript

#### 1. Introducción Técnica: ¿Qué son los Eventos?

En el mundo real, un evento es algo que sucede: suena el timbre, empieza a llover, alguien te toca el hombro.

En el navegador web, los **Eventos** son exactamente lo mismo. Son señales que indican que algo ha ocurrido en la página. Sin eventos, una página web es solo un documento estático, como un PDF. Los eventos son el corazón de la **interactividad**.

Ejemplos de eventos:

* Un usuario hace **clic** en un botón (`click`).
* El usuario **mueve el ratón** sobre una imagen (`mouseover`).
* El usuario **presiona una tecla** en un formulario (`keydown`).
* La página web termina de **cargar** por completo (`load`).
* Un formulario se **envía** (`submit`).

JavaScript funciona como un "centinela". Le decimos: *"Vigila este botón, y si ocurre el evento 'click', ejecuta esta función"*. A esa función que se ejecuta cuando ocurre el evento la llamamos **Event Handler** (Manejador de eventos) o **Callback**.

#### 2. Sintaxis y Reglas: Cómo crear y escuchar eventos

Hay tres formas de usar eventos en la historia de la web, pero solo una es la "profesional" hoy en día.

##### 2.1. La forma antigua (Mala práctica - ¡Evitar!)

Usar atributos HTML. Mezcla contenido (HTML) con comportamiento (JS). Ensucia el código.
``
`<button onclick="alert('Hola')">Púlsame</button>`

##### 2.2. La forma intermedia (Aceptable pero limitada)

Usar propiedades del DOM. Es mejor que la anterior, pero solo permite una función por evento.

```javascript
const miBoton = document.querySelector('#miBoton');
// Si vuelves a asignar miBoton.onclick, sobrescribes esta función.
miBoton.onclick = function() {
    console.log("Botón pulsado");
};
```

##### 2.3. La forma moderna y profesional: `addEventListener`

Esta es la forma estándar. Es como decir "añade un oyente". Permite tener múltiples funciones reaccionando al mismo evento en el mismo elemento.

**Sintaxis:**
`elemento.addEventListener('nombreDelEvento', funciónAManejar);`

**Ejemplo Detallado:**

Supongamos este HTML:

```html
<button id="btn-guardar">Guardar Cambios</button>
<input type="text" id="campo-nombre" placeholder="Escribe tu nombre">
```

Vamos a darle vida con JavaScript:

```javascript
// 1. Primero, seleccionamos los elementos del DOM
const botonGuardar = document.querySelector('#btn-guardar');
const campoNombre = document.querySelector('#campo-nombre');

// --- EJEMPLO 1: Evento de Clic ---

// Definimos la función que actuará como "Manejador" (Handler)
function manejarClick() {
    alert("¡Has hecho clic en Guardar!");
    botonGuardar.style.backgroundColor = "#28a745"; // Cambiar a verde
    botonGuardar.textContent = "¡Guardado!";
}

// Le decimos al botón que "escuche" el evento 'click'
// IMPORTANTE: Pasamos el nombre de la función 'manejarClick' SIN PARENTESIS ().
// Si ponemos manejarClick(), la función se ejecutaría inmediatamente al cargar la página.
botonGuardar.addEventListener('click', manejarClick);


// --- EJEMPLO 2: Evento de Teclado y el Objeto 'event' ---

// A menudo usamos funciones flecha (arrow functions) anónimas directamente.
// Fíjate en la 'e' dentro de los paréntesis: (e) => ...
// Esa 'e' es el "Objeto Evento". Contiene toda la información sobre lo que acaba de pasar.

campoNombre.addEventListener('keydown', (e) => {
    // 'e' (o 'event') es un objeto que el navegador nos regala automáticamente.
    console.log("Ha ocurrido un evento de tipo:", e.type);

    // e.key nos dice qué tecla exacta se presionó.
    console.log("Has presionado la tecla:", e.key);

    if (e.key === 'Enter') {
        console.log("¡El usuario ha pulsado ENTER para enviar!");
        // Podríamos llamar a una función de validación aquí.
    }
});

// --- EJEMPLO 3: El poder de 'e.target' ---
// e.target nos dice EXACTAMENTE sobre qué elemento ocurrió el evento.
// Muy útil si tienes varios botones que hacen cosas similares.

const contenedorBotones = document.querySelector('#contenedor-acciones');
// Imaginemos que dentro hay botones <button class="accion">Borrar</button>, etc.

contenedorBotones.addEventListener('click', (e) => {
    // Verificamos si lo que se pulsó fue realmente un botón de acción
    if (e.target.classList.contains('accion')) {
        console.log("Se pulsó el botón con texto:", e.target.textContent);
        // e.target es el botón específico que recibió el clic.
    }
});
```

#### 3. Diagramas Conceptuales: El Flujo de un Evento

Visualicemos cómo el navegador procesa un clic.

```mermaid
sequenceDiagram
    actor Usuario
    participant Navegador
    participant ElementoDOM as Botón (DOM)
    participant JS as Motor JavaScript

    Usuario->>Navegador: Hace Clic físico en el ratón
    Navegador->>ElementoDOM: Detecta que el clic fue sobre el Botón
    ElementoDOM-->>JS: Dispara el evento 'click'
    Note over JS: ¿Hay algún "listener" <br/>para 'click' en este botón?
    alt Sí, hay un addEventListener
        JS->>JS: Ejecuta la función "callback" asociada (el manejador)
    else No hay listener
        JS->>JS: No hace nada
    end
```

#### 4. Errores Comunes: ¡Cuidado con...!

1. **Olvidar las comillas en el nombre del evento:** Escribir `addEventListener(click, ...)` en lugar de `addEventListener('click', ...)`. El nombre del evento es un string.
2. **Poner paréntesis a la función callback:** Escribir `addEventListener('click', miFuncion())`. Esto ejecuta la función *al cargar la página*, no al hacer clic. Debes pasar la referencia: `addEventListener('click', miFuncion)`.
3. **Confundir el nombre del evento:** Usar `'onclick'` dentro de `addEventListener`. El nombre del evento es solo `'click'`, `'mouseover'`, etc. El prefijo "on" es solo para atributos HTML o propiedades del DOM antiguas.
4. **No entender el objeto `event` (e):** Intentar adivinar qué tecla se pulsó o en qué coordenadas ocurrió el clic sin usar el objeto que la función recibe como parámetro. ¡Úsalo, es tu amigo!

#### 5. Tabla de Referencia: Eventos Habituales

Estos son solo algunos de los cientos de eventos disponibles, pero son los que usarás el 80% del tiempo.

| Tipo de Evento  | Nombre del Evento (`'...'`) | ¿Cuándo ocurre?                                                             |
| --------------- | --------------------------- | --------------------------------------------------------------------------- |
| **Ratón**       | `click`                     | El usuario hace clic (pulsar y soltar) con el botón principal.              |
|                 | `dblclick`                  | Doble clic rápido.                                                          |
|                 | `mouseenter` / `mouseleave` | El ratón entra o sale del área de un elemento.                              |
| **Teclado**     | `keydown`                   | El usuario presiona una tecla hacia abajo.                                  |
|                 | `keyup`                     | El usuario suelta una tecla.                                                |
| **Formularios** | `submit`                    | Un formulario intenta enviarse (¡Muy útil para validarlo antes!).           |
|                 | `change`                    | El valor de un input, select o checkbox ha cambiado y perdido el foco.      |
|                 | `input`                     | El valor de un input cambia (ocurre en tiempo real mientras escribes).      |
| **Documento**   | `DOMContentLoaded`          | El HTML inicial se ha cargado y parseado completamente (el DOM está listo). |
|                 | `load`                      | Toda la página (incluyendo imágenes, CSS externos) ha terminado de cargar.  |