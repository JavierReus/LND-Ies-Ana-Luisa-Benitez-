
# 🏠 Tarea para Casa: Práctica de DOM y Eventos 

**Instrucciones generales:**

* Crea los archivos necesarios (HTML, CSS, JS).
* **Objetivo:** Que todo funcione mediante manipulación del DOM y que el diseño cumpla con las descripciones visuales indicadas.
* **Prohibido:** Usar atributos `onclick` en el HTML.

---

### 🟢 Ejercicio 1: El Contador de "Me Gusta"

**Nivel:** Básico

**El Escenario:**
Estás creando el prototipo de una tarjeta para una red social. Necesitamos probar la funcionalidad básica de dar "Like".

**Funcionalidad (JS):**

1. Crea una variable contador que empiece en 0.
2. Al hacer clic en el botón "Dar Like", el contador debe aumentar.
3. Actualiza el texto para que diga: "A X personas les gusta esto".

**Requisitos Visuales (CSS):**

* **La Tarjeta:** El contenido no puede estar suelto en la página. Debe estar agrupado dentro de un recuadro que tenga un borde visible o una sombra suave para que parezca una tarjeta.
* **Espaciado Interno:** El texto no debe tocar los bordes de la tarjeta. Dale "aire" o espacio interior para que el contenido respire.
* **Separación:** El título, el texto del contador y el botón no pueden estar pegados unos a otros. Debe haber una separación clara entre cada elemento.
* **El Botón:** Debe parecer interactivo. Cambia el cursor cuando pasas el ratón por encima y asegúrate de que tenga un color de fondo que contraste con el texto del botón.

---

### 🟡 Ejercicio 2: El Portero de Discoteca

**Nivel:** Intermedio

**El Escenario:**
Una web necesita verificar la edad del usuario (Input) antes de dejarle pasar.

**Funcionalidad (JS):**

1. Al pulsar el botón, lee el valor numérico del input.
2. **Si es < 18:** Muestra "Acceso Denegado" en color rojo.
3. **Si es >= 18:** Muestra "Acceso Permitido" en color verde.
4. Borra el número del input después de comprobarlo.

**Requisitos Visuales (CSS):**

* **Alineación:** Intenta que el formulario esté centrado en la mitad de la pantalla (o al menos, separado del borde izquierdo del navegador).
* **El Input:** Debe tener un tamaño cómodo para escribir. No lo dejes con el tamaño minúsculo por defecto.
* **Distancia:** Separa el campo de escritura del botón de verificar. No queremos que el usuario se equivoque por estar todo apelotonado.
* **El Mensaje:** El texto donde saldrá el resultado (Permitido/Denegado) debe ser un poco más grande que el texto normal o estar en negrita, para que llame la atención del usuario en cuanto aparezca.

---

### 🔴 Ejercicio 3: El Interruptor de Modo Oscuro

**Nivel:** Avanzado

**El Escenario:**
Implementar un botón que cambie toda la página de "Modo Día" a "Modo Noche".

**Funcionalidad (JS):**

1. Al pulsar el botón, usa `classList.toggle` para activar/desactivar una clase en el `body`.
2. Cambia el texto del botón: de "Ir a modo Oscuro" a "Ir a modo Claro" según corresponda.

**Requisitos Visuales (CSS):**

* **Modo Claro (Por defecto):** Fondo de página claro y texto oscuro. Todo debe leerse con facilidad.
* **Modo Oscuro (Clase especial):** Fondo de página muy oscuro (evita el negro puro, mejor un gris muy oscuro) y texto claro.
* **El Botón:** Debe estar colocado en una posición fija o destacada (por ejemplo, arriba a la derecha o centrado arriba) y separado del resto del contenido del artículo.
* **Contenido:** Los párrafos y las listas deben tener una separación generosa entre líneas para facilitar la lectura. Que no parezca un "ladrillo" de texto.

---

### 💡 Consejo del Profesor

Cuando leáis "Separación entre elementos", pensad en qué propiedad crea espacio *fuera* del elemento. Cuando leáis "Espacio interno" o "aire dentro de la tarjeta", pensad en qué propiedad crea espacio *dentro* del borde. ¡A programar!