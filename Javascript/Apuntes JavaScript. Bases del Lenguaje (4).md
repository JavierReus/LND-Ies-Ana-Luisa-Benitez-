# JavaScript – Bases del Lenguaje

## 1. Introducción técnica

JavaScript (JS) es un **lenguaje de programación interpretado**, de **tipado dinámico** y **orientado a eventos**, utilizado principalmente para dotar de **interactividad** a las páginas web. Es uno de los **tres pilares del desarrollo web**, junto con **HTML** (estructura) y **CSS** (presentación).

En el mercado laboral actual, JavaScript es **imprescindible**: se usa tanto en el **frontend** (navegador) como en el **backend** (Node.js), en aplicaciones web, móviles, de escritorio y en servicios en la nube.

---

## 2. ¿Dónde se ejecuta JavaScript?

- **En el navegador**: Chrome, Firefox, Edge, etc.
- **En el servidor**: mediante **Node.js**.

En LMSGI nos centraremos principalmente en **JavaScript en el navegador**, integrado con HTML y el DOM.

---

## 3. Inclusión de JavaScript en HTML

### 3.1. Código embebido

```html
<script>
  console.log("Hola mundo");
</script>
```

### 3.2. Archivo externo (recomendado)

```html
<script src="js/app.js"></script>
```

**Buenas prácticas**:

- Colocar el `<script>` **al final del `<body>`** o usar `defer`.
- Separar estructura (HTML) y lógica (JS).

```html
<script src="js/app.js" defer></script>
```

---

## 4. Comentarios

```javascript
// Comentario de una línea

/*
  Comentario
  de varias líneas
*/
```

---

## 5. Variables y constantes

### 5.1. `var` (NO recomendado)

```javascript
var edad = 18;
```

Problemas: ámbito global o de función, reasignaciones peligrosas.

### 5.2. `let`

```javascript
let nombre = "Ana";
nombre = "Laura";
```

- Ámbito de bloque
- Reasignable

### 5.3. `const`

```javascript
const PI = 3.1416;
```

- No permite reasignación
- Obligatoria inicialización

> ⚠️ `const` **no hace inmutable el contenido**, solo la referencia.

---

## 6. Tipos de datos

### 6.1. Primitivos

```javascript
let numero = 10;        // Number
let texto = "Hola";   // String
let activo = true;     // Boolean
let indefinido;        // undefined
let nulo = null;       // null
```

### 6.2. Complejos

```javascript
let persona = {
  nombre: "Ana",
  edad: 30
};

let numeros = [1, 2, 3];
```

### 6.3. `typeof`

```javascript
typeof 10;        // "number"
typeof "hola";  // "string"
typeof null;     // "object" (error histórico)
```

---

## 7. Operadores

### 7.1. Aritméticos

```javascript
+, -, *, /, %, **
```

### 7.2. Comparación

```javascript
==   // Igualdad NO estricta
===  // Igualdad estricta
!=
!==
< > <= >=
```

```javascript
5 == "5";   // true
5 === "5";  // false
```

### 7.3. Lógicos

```javascript
&&   // AND
||   // OR
!    // NOT
```

---

## 8. Conversión de tipos

```javascript
Number("10");   // 10
String(25);      // "25"
Boolean(0);      // false
```

---

## 9. Estructuras de control

### 9.1. Condicional `if`

```javascript
if (edad >= 18) {
  console.log("Mayor de edad");
} else {
  console.log("Menor de edad");
}
```

### 9.2. `switch`

```javascript
switch (dia) {
  case 1:
    console.log("Lunes");
    break;
  default:
    console.log("Otro día");
}
```

---

## 10. Bucles

### 10.1. `for`

```javascript
for (let i = 0; i < 5; i++) {
  console.log(i);
}
```

### 10.2. `while`

```javascript
let i = 0;
while (i < 5) {
  i++;
}
```

### 10.3. `for...of`

```javascript
for (let n of numeros) {
  console.log(n);
}
```

---

## 11. Funciones

### 11.1. Función clásica

```javascript
function sumar(a, b) {
  return a + b;
}
```

### 11.2. Función flecha

```javascript
const sumar = (a, b) => a + b;
```

---

## 12. Arrays

```javascript
let frutas = ["manzana", "pera"];

frutas.push("plátano");
frutas.pop();
```

Métodos importantes:

- `push`, `pop`
- `shift`, `unshift`
- `length`
- `forEach`

---

## 13. Objetos

```javascript
let alumno = {
  nombre: "Carlos",
  edad: 20,
  saludar() {
    console.log("Hola");
  }
};
```

Acceso:

```javascript
alumno.nombre;
alumno["edad"];
```

---

## 14. Introducción al DOM

El **DOM (Document Object Model)** representa el HTML como un **árbol de nodos** manipulable desde JavaScript.

```javascript
document.getElementById("titulo");
document.querySelector(".clase");
```

---

## 15. Eventos

```html
<button id="btn">Pulsar</button>
```

```javascript
document.getElementById("btn").addEventListener("click", () => {
  alert("Botón pulsado");
});
```

---

## 16. Errores comunes – Cuidado con...

- Usar `==` en lugar de `===`
- Abusar de `var`
- No entender el ámbito de bloque
- Modificar el DOM antes de que cargue la página
- Mezclar JS dentro del HTML

---

## 17. Tabla de referencia rápida

| Concepto          | Ejemplo             |
| ----------------- | ------------------- |
| Declarar variable | `let x = 5;`        |
| Constante         | `const IVA = 0.21;` |
| Función           | `function f(){}`    |
| Flecha            | `() => {}`          |
| Condicional       | `if / else`         |
| Bucle             | `for`, `while`      |
| Evento            | `addEventListener`  |
| DOM               | `querySelector`     |

---

## 18. Relación con LMSGI

Estos contenidos se relacionan directamente con:

- Manipulación de documentos HTML
- Interacción con el usuario
- Consumo de datos (JSON, APIs)
- Bases para frameworks modernos (Vue, React)

---

**Documento base para CFGS DAW – Lenguaje de Marcas y Sistemas de Gestión de Información**

---

# BLOQUE 2 · JavaScript y el DOM (Document Object Model)

## 19. Introducción técnica

El **DOM (Document Object Model)** es la representación interna que hace el navegador de un documento HTML en forma de **árbol de nodos**. JavaScript utiliza el DOM para **leer, modificar y reaccionar** ante cambios en la página web.

Este bloque es **clave en LMSGI**, ya que conecta directamente **Lenguaje de Marcas (HTML)** con **programación (JavaScript)**.

---

## 20. El árbol DOM (concepto)

Un documento HTML se transforma en una estructura jerárquica:

- `document`
  - `html`
    - `head`
    - `body`
      - `h1`
      - `p`
      - `div`

👉 Cada etiqueta es un **nodo**.

---

## 21. Acceso al DOM

### 21.1. Métodos clásicos

```javascript
document.getElementById("titulo");
document.getElementsByClassName("item");
document.getElementsByTagName("p");
```

### 21.2. Selectores modernos (recomendado)

```javascript
document.querySelector("#titulo");
document.querySelector(".item");
document.querySelectorAll("p");
```

> `querySelector` usa **selectores CSS**, lo que unifica conocimientos.

---

## 22. Manipulación de contenido

### 22.1. Texto

```javascript
element.textContent = "Nuevo texto";
element.innerText = "Texto visible";
```

### 22.2. HTML interno

```javascript
element.innerHTML = "<strong>Importante</strong>";
```

⚠️ **Cuidado** con `innerHTML`: riesgo de inyección de código.

---

## 23. Manipulación de atributos

```javascript
element.getAttribute("href");
element.setAttribute("title", "Enlace");
element.removeAttribute("disabled");
```

Acceso directo:

```javascript
element.id = "nuevoId";
element.value = "texto";
```

---

## 24. Clases CSS desde JavaScript

```javascript
element.classList.add("activo");
element.classList.remove("oculto");
element.classList.toggle("visible");
```

Muy usado para:

- Mostrar / ocultar elementos
- Validaciones
- Animaciones CSS

---

## 25. Creación y eliminación de nodos

### 25.1. Crear elementos

```javascript
const p = document.createElement("p");
p.textContent = "Nuevo párrafo";
```

### 25.2. Insertar en el DOM

```javascript
document.body.appendChild(p);
```

### 25.3. Eliminar

```javascript
element.remove();
```

---

## 26. Eventos en profundidad

### 26.1. Concepto

Un **evento** es cualquier acción del usuario o del navegador:

- `click`
- `input`
- `submit`
- `load`

---

### 26.2. Asociación correcta

```javascript
btn.addEventListener("click", manejarClick);

function manejarClick() {
  console.log("Click");
}
```

---

### 26.3. Evento con función flecha

```javascript
btn.addEventListener("click", () => {
  alert("Pulsado");
});
```

---

## 27. El objeto `event`

```javascript
btn.addEventListener("click", (event) => {
  console.log(event.target);
});
```

Usos comunes:

- Saber qué elemento lanzó el evento
- Cancelar comportamiento por defecto

```javascript
event.preventDefault();
```

---

## 28. Formularios en JavaScript

### 28.1. Acceso

```javascript
const formulario = document.querySelector("form");
```

### 28.2. Evento `submit`

```javascript
formulario.addEventListener("submit", (e) => {
  e.preventDefault();
});
```

---

## 29. Lectura de valores

```javascript
const nombre = document.querySelector("#nombre").value;
```

---

## 30. Validación básica

```javascript
if (nombre === "") {
  alert("Campo obligatorio");
}
```

---

## 31. Errores comunes – Cuidado con...

- Usar `innerHTML` sin control
- No esperar a que cargue el DOM
- Asignar eventos dentro de bucles mal controlados
- No usar `preventDefault()` en formularios

---

## 32. Tabla de referencia rápida – DOM

| Acción        | Método             |
| ------------- | ------------------ |
| Seleccionar   | `querySelector`    |
| Cambiar texto | `textContent`      |
| Cambiar HTML  | `innerHTML`        |
| Clases CSS    | `classList`        |
| Crear nodo    | `createElement`    |
| Evento        | `addEventListener` |

---

**Fin del Bloque 2 – JavaScript y DOM**
