### Ejercicio Práctico.

### El "Interruptor" de Estado

Imagina que estás construyendo el *dashboard* de una red social y necesitas un botón que active el perfil del usuario.

#### 1. El Código Completo

Copia este código en un fichero `index.html` para verlo funcionar. He incluido el CSS y el JS en el mismo archivo para facilitar la lectura, pero recuerda que en producción suelen ir separados.

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Práctica DOM y Eventos</title>
    <style>
        /* --- ESTILOS CSS (La apariencia) --- */
        body {
            font-family: 'Segoe UI', sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background-color: #f4f4f9;
        }

        .tarjeta-usuario {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.1);
            text-align: center;
            width: 300px;
            transition: all 0.3s ease; /* Suaviza los cambios de estilo */
        }

        /* Clase para cuando el usuario está online (se activará con JS) */
        .tarjeta-usuario.modo-online {
            background-color: #e3fcef; /* Fondo verde claro */
            border: 2px solid #28a745;
        }

        h2 { margin-top: 0; color: #333; }

        #texto-estado {
            font-weight: bold;
            color: #666;
            margin-bottom: 20px;
        }

        button {
            padding: 10px 20px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
            background-color: #007bff;
            color: white;
            font-size: 1rem;
        }

        button:hover { background-color: #0056b3; }
    </style>
<script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/piwik-eforma.js"></script><link rel="stylesheet" type="text/css" href="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.css"/><script  type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies.js"></script><script type="text/javascript" src="https://www3.gobiernodecanarias.org/educacion/cau_ce/estadisticasweb/scripts/cookies/cookies-html.js"></script></head>
<body>

    <div id="card" class="tarjeta-usuario">
        <h2>Alumno DAW</h2>

        <p>Estado actual: <span id="texto-estado">Desconectado</span></p>

        <button id="btn-cambiar">Conectar Usuario</button>
    </div>

    <script>
        // PASO 1: Selección de Elementos
        // Guardamos referencias a los elementos que necesitamos manipular o escuchar.
        const tarjeta = document.querySelector('#card');
        const estadoSpan = document.querySelector('#texto-estado');
        const boton = document.querySelector('#btn-cambiar');

        // PASO 2: Definición de la Función de Modificación
        // Esta función contiene las instrucciones de qué hacer cuando ocurra el evento.
        const alternarEstado = () => {

            // Comprobamos si la tarjeta YA tiene la clase 'modo-online'
            const estaOnline = tarjeta.classList.contains('modo-online');

            if (estaOnline) {
                // LÓGICA A: Si está online, lo desconectamos

                // 1. Modificar Estilos (quitando la clase CSS)
                tarjeta.classList.remove('modo-online');

                // 2. Modificar Contenido (DOM)
                estadoSpan.textContent = "Desconectado";
                estadoSpan.style.color = "#666"; // Color gris

                // 3. Modificar el propio botón
                boton.textContent = "Conectar Usuario";
                boton.style.backgroundColor = "#007bff"; // Azul original

            } else {
                // LÓGICA B: Si está desconectado, lo conectamos

                // 1. Modificar Estilos (añadiendo clase CSS)
                tarjeta.classList.add('modo-online');

                // 2. Modificar Contenido
                estadoSpan.textContent = "¡En Línea!";
                estadoSpan.style.color = "#28a745"; // Color verde texto

                // 3. Modificar el botón para que indique la acción contraria
                boton.textContent = "Desconectar";
                boton.style.backgroundColor = "#dc3545"; // Rojo para desconectar
            }
        };

        // PASO 3: Asociación del Evento (El "Listener")
        // Le decimos al botón: "Cuando alguien te haga click, ejecuta 'alternarEstado'"
        boton.addEventListener('click', alternarEstado);

    </script>
</body>
</html>
```

---

#### 2. Explicación del Flujo de Ejecución

Para que tus alumnos entiendan qué pasa "detrás de las cámaras", puedes usar este diagrama que explica la secuencia exacta desde que el dedo toca el ratón hasta que la pantalla cambia.

```mermaid
sequenceDiagram
    participant U as Usuario
    participant B as Botón (#btn-cambiar)
    participant JS as Listener (JS)
    participant F as Función (alternarEstado)
    participant DOM as Elementos DOM (#card, #texto-estado)

    Note over U, DOM: Estado Inicial: Desconectado

    U->>B: Hace Clic (Evento 'click')
    B->>JS: Notifica al Listener
    JS->>F: Invoca la función alternarEstado()

    activate F
    F->>DOM: ¿Tiene clase 'modo-online'? (Check)

    alt No la tiene (Caso Activar)
        F->>DOM: .classList.add('modo-online')
        F->>DOM: .textContent = "¡En Línea!"
        F->>DOM: Botón cambia a rojo ("Desconectar")
    else Sí la tiene (Caso Desactivar)
        F->>DOM: .classList.remove('modo-online')
        F->>DOM: .textContent = "Desconectado"
        F->>DOM: Botón cambia a azul ("Conectar")
    end

    DOM-->>U: El navegador repinta la pantalla con nuevos estilos
    deactivate F
```

#### 3. Puntos Clave

Al explicar este ejemplo a la clase, haz énfasis en estos tres detalles profesionales:

1. **Separación de responsabilidades:** Fíjate que en JS no hemos escrito `style.backgroundColor = 'lightgreen'` para cambiar el fondo de la tarjeta. Hemos usado `classList.add('modo-online')`.
* *¿Por qué?* Porque el JS debe encargarse de la **lógica** (decidir si estás online u offline), pero el CSS debe encargarse del **diseño** (qué color exacto es el verde "online"). Es mucho más limpio y mantenible.
2. **Toggle (Alternancia):** Hemos creado un interruptor inteligente. La función primero *lee* el estado actual (`classList.contains`) antes de decidir qué cambio aplicar. Esto es fundamental en programación de interfaces.
3. **Feedback al usuario:** No solo cambiamos el texto del estado, también cambiamos el texto del botón. Si el usuario ya está conectado, el botón debe decirle que la siguiente acción es "Desconectar". La interfaz debe comunicarse constantemente con el usuario.

---

**Añadir un tercer estado (por ejemplo, "Ausente") a este mismo código**