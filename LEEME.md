# CuisiLand: aventuras con regletas de Cuisenaire

Juego educativo para niños de 5 a 10 años: construir, medir y descubrir con regletas.

## Qué trae esta versión

- **Menú CuisiLand:** paisaje de fantasía con velo violeta, título dorado con borde negro y botón verde «Explorar».
- **¿Quién va a jugar?:** al explorar se elige Estudiante o Docente. El estudiante escribe su nombre
  y no ve ninguna opción de docente (así no puede ver las soluciones). En el juego se le llama
  por su personaje y su nombre, por ejemplo «Mago Lucas».
- **Salir:** el botón «Salir» de la cabecera pregunta antes; si se confirma, se borran el nombre,
  las estrellas y las insignias, y se vuelve al menú.
- **Modo docente:** guía de clase, mapa de retos con todo abierto y, debajo de cada reto, el panel
  «Para el docente: cómo resolverlo» con los pasos, la respuesta, un ejemplo dibujado y el botón
  «Mostrar la solución en el reto» para proyectarla a la clase.
- **Personajes por edad:** Aventurero (5 y 6 años, complejidad básica), Pirata (7 y 8, intermedia),
  Caballero (9, avanzada) y Mago (10, maestra). Al elegirlo se asigna la complejidad.
  Botones «Iniciar aventura» (verde) y «Volver al menú» (rojo).
- **Mapa de aventura:** cada actividad es un camino de juego de mesa sobre un paisaje
  (jungla, playa, barcos piratas, biblioteca, castillo, pantano y cielo con dragones).
  Cada reto superado abre la siguiente casilla y el camino dorado avanza.
- **Cofres y artefactos:** al terminar un camino se abre un cofre con un artefacto misterioso;
  los artefactos son las insignias de la mochila de cada módulo.
- **Final:** al completar los dos módulos aparece el personaje elegido con todas sus insignias.
- **Draco, el dragón guía:** acompaña cada reto a la derecha del tablero. Da pistas solo cuando el niño hace clic en «Dame una pista»; si se equivoca, lo anima y le avisa que tiene una pista lista.
- **Misión y Cómo jugar:** la consigna aparece en letra grande con los colores de las regletas y los números resaltados, y las instrucciones van en tarjetas numeradas.
- **Estilo:** fondo mágico turquesa y morado, títulos con letra de juego dorada (Russo One)
  y textos en Fredoka. Los personajes y paisajes son imágenes incrustadas en el index.html.
- Módulo 1 Familiarización (45 retos) y Módulo 2 Medición (54 retos), sin sonidos.

## Carpetas

- `web/index.html`: el juego completo en un solo archivo (con las imágenes dentro). Es el que editas.
- `web/imagenes/`: las imágenes originales de los personajes (PNG transparentes) y de los mundos (JPG).
- `java-backend/`: proyecto Java 21 (Maven + Spring Boot 0.3.0). Sirve el juego en http://localhost:8080.
  Incluye `Personaje` y la complejidad «Maestra»; 26 pruebas automáticas.
  - `java-backend/src/main/resources/static/index.html`: copia del juego. Si editas `web/index.html`, cópialo aquí.
- `docs/video-regletas.mp4`: minivideo «¿Por qué cada regleta es un número?».

## Correr

- **Solo el juego:** doble clic en `web/index.html` (funciona igual con o sin internet).
- **VS Code:** clic derecho en `web/index.html` → «Open with Live Server».
- **NetBeans:** File → Open Project → `java-backend` → Run Project (F6) → http://localhost:8080.


## Seguridad y código

En esta versión el código del juego y del backend ya no lleva comentarios y el `index.html` está
compactado, para que sea más difícil de leer y de modificar. Se agregaron estas protecciones:

- **Clic derecho e inspección bloqueados** en el juego (F12, Ctrl+U y las combinaciones de herramientas
  de desarrollo). Es un freno para niños curiosos, no para un experto.
- **Datos guardados a prueba de corrupción:** si el progreso guardado en el navegador está dañado o
  manipulado, el juego lo descarta y empieza de cero en lugar de romperse.
- **Cabeceras de seguridad en el backend Java** (`FiltroSeguridad.java`): CSP, X-Frame-Options,
  X-Content-Type-Options, Referrer-Policy y Permissions-Policy. Evitan incrustar el juego en otra
  página y restringen de dónde carga recursos.
- El backend ya no muestra detalles de errores internos (`application.properties`).

Importante: un juego web siempre envía su código al navegador, así que no se puede ocultar por completo.
La seguridad fuerte se logra sirviendo todo por **HTTPS** desde el backend. Para editar el código con
comentarios, usa una de las versiones anteriores del proyecto (los zips que ya descargaste) como referencia.

## Dónde cambiar cosas (busca la marca con Ctrl+F)

| Marca | Qué contiene |
|---|---|
| [S02] y final de [S10] | Colores y estilos (fondo mágico, títulos dorados, botones) |
| [S11] | Cabecera del juego |
| [S18] | Complejidad por edad (`COMPLEJIDAD`) y personajes (`PERSONAJES`) |
| [S19] / [S20] | Retos de Medición / Familiarización |
| [S24] | Menú, ¿quién va a jugar?, nombre, salir, guía de solución del docente (`guiaReto`), elegir personaje, mapa con caminos, mundos (`MUNDOS`, `VIAJE`), artefactos, mochila, celebraciones y final |
| [S33] | Estrellas y ventana de logro |
| [S38] | Imágenes incrustadas (personajes y paisajes) |
