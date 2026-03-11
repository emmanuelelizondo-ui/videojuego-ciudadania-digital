# Videojuego ciudadanía digital

Este repositorio contiene un **videojuego educativo en 2D** desarrollado con HTML5 Canvas y la Web Audio API.  El objetivo es enseñar a niños de aproximadamente 7 años sobre la **importancia de las contraseñas seguras y la privacidad en línea** de una manera divertida.

## Descripción del juego

En un mundo submarino oscuro y lleno de burbujas, controlas a una pequeñasita azul que debe avanzar esquivando peligros y recogiendo objetos beneficiosos:

- **Obstáculos malos**: representan contraseñas débiles, espías y hackers; si te tocan pierdes una vida.
- **Elementos buenos**: escudos, candados y estrellas que aumentan tu puntuación cuando los recolectas.
- **Estalactitas y estalagmitas**: picos que adornan la parte superior e inferior del escenario y actúan como límites.
- **Vidas y puntuación**: dispones de 5 corazones y vas sumando estrellas al recoger objetos buenos.
- **Consejos educativos**: aparecen como pequeños mensajes durante la partida y en la pantalla de fin de juego, con tips para crear contraseñas fuertes y proteger tu privacidad.
- **Música y sonidos**: todo el audio se genera en tiempo real mediante la Web Audio API (no hay archivos de audio externos). Incluye música de fondo con bajos y arpegios y efectos de sonido para choques, rebotes, colecta de objetos y fin de juego. Puedes silenciarlo con el botón de altavoz.

## Controles

- **Mover arriba**: tecla **W** o flecha **↑**
- **Mover abajo**: tecla **S** o flecha **↓**
- **Silenciar/activar sonido**: botón con icono de altavoz en la esquina superior derecha.
- **Reiniciar**: al perder todas las vidas, pulsa el botón "Reintentar" o la barra espaciadora para empezar de nuevo.

## Cómo ejecutar el juego

1. Descarga o clona este repositorio.
2. Abre el archivo **`index.html`** en un navegador moderno compatible con Canvas y Web Audio (Chrome, Firefox, Edge, Safari...).
3. El juego se ejecutará directamente en la página. Se recomienda activar el sonido para disfrutar de la música y los efectos.

No se requieren servidores ni configuraciones adicionales: todo el juego está contenido en un único archivo HTML.

## Personalización

El código está comentado para facilitar su comprensión. Si deseas sustituir la pecesita por una imagen real, busca el comentario `TODO: reemplazar la pecesita por imagen` en la función de dibujo del jugador y adapta ese fragmento para cargar y dibujar tu PNG.

## Licencia

Este proyecto se entrega como ejemplo educativo sin una licencia explícita. Puedes usarlo y modificarlo para fines personales o educativos.