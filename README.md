# Sistema Solar Interactivo en Three.js

**1. Descripción del trabajo realizado**
He desarrollado un simulador del sistema solar en 3D utilizando la librería Three.js. El proyecto incluye el Sol como estrella central y los ocho planetas principales, además de varias lunas representativas (la Luna terrestre, Ío, Europa, Ganímedes y Titán). Cada astro cuenta con sus propias texturas y orbita a velocidades y distancias relativas calculadas matemáticamente en el bucle de animación (`animationLoop`). 

Para la navegación y control, he integrado la librería `lil-gui`, creando un menú desplegable en la esquina superior derecha que permite cambiar fácilmente entre diferentes modos de interacción y visualización. He gestionado los eventos del ratón (`mousedown`, `mousemove`, `mouseup`) para diferenciar clics de rotaciones de cámara, protegiendo la interfaz de interacciones accidentales con el lienzo 3D.

**2. Funcionalidades interactivas (Extras implementados)**
He diseñado el proyecto buscando que la interfaz sea totalmente intuitiva (autocompleta), de modo que cualquier usuario pueda utilizarla sin leer documentación previa. Las funcionalidades principales incluyen:
* **Generación de astros interactiva:** Si se selecciona el modo "Planetas" o "Satelite", al hacer clic en cualquier punto del espacio tridimensional, el programa calcula la distancia de la órbita basándose en las coordenadas X e Y del clic, y dibuja el astro seleccionado trazando también la línea de su órbita (`EllipseCurve`).
* **Reposicionamiento de la nave espacial:** En el modo "Posicionar Nave", al hacer clic cerca de un planeta, el código identifica el cuerpo celeste más cercano, elimina la nave anterior (liberando correctamente su geometría y materiales de la memoria con `.dispose()`) y genera una nueva. Además, calcula el tamaño del planeta de forma dinámica para que la órbita de la nave siempre sea segura y no quede dentro del planeta.
* **Cámaras dinámicas:** A través del menú, el usuario puede alternar entre la "Vista General" (que muestra todo el sistema centrado en el Sol) y la "Vista Nave". En esta última, la cámara sigue constantemente la posición de la nave y enfoca dinámicamente (`camcontrols.target.copy`) el centro del planeta al que está orbitando en ese momento, logrando una experiencia inmersiva.

**3. Enfoque didáctico y visual**
He adaptado el tamaño de los planetas, las lunas y las distancias orbitales basándome en una escala relativa (donde la Tierra tiene un radio de 0.5 unidades). Dado que el espacio a escala 1:1 haría que los planetas fuesen invisibles, esta escala proporcional nos permite apreciar visualmente las diferencias de tamaño (por ejemplo, Júpiter mucho más masivo que Marte) y el orden de los astros sin perder la estética del simulador. La inclusión de órbitas dibujadas ayuda a comprender el recorrido de cada cuerpo celeste.

**4. Fuentes y recursos utilizados**
* **Librerías principales:** Core de Three.js, `OrbitControls` para el movimiento fluido de la cámara y `lil-gui` para el menú interactivo.
* **Texturas (Imágenes):** Las texturas de los planetas, lunas y el Sol en resoluciones 2K/8K se han obtenido de repositorios de uso libre como Solar System Scope y Planet Pixel Emporium (referenciados en la carpeta `src/texturas`).
* **Documentación oficial:** Referencia a la documentación de Three.js para la limpieza de memoria y uso del `Raycaster`.

**5. Demostración en vídeo**
Los siguientes vídeos muestra la ejecución del proyecto en el navegador, demostrando la fluidez de las órbitas, el uso de la interfaz, la creación de planetas y lunas mediante clics, y el cambio interactivo a la vista subjetiva de la nave.

Vídeo de la creación de planetas y lunas mediante clics:

https://github.com/user-attachments/assets/9819c102-65a1-44f0-b2f0-4220bd545441


Vídeo perspectiva de la nave y colocación de la nave: 

https://github.com/user-attachments/assets/7eee4a21-9ab4-462d-aa4d-96ee53e68eec


