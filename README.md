# Piedra, papel o tijera · MediaPipe

[Abrir proyecto](https://ambrosiovaldesbw.github.io/Modulo-01-MediaPipe/) · [Ficha en el portafolio](https://ambrosiovaldesbw.github.io/Miportafolio/proyectos/cachipun.html)

Ejercicio del Taller de Diseño de Interfaces de la Universidad Adolfo Ibáñez. Juego contra el computador controlado con una mano y una cámara web.

[Probar el juego](https://ambrosiovaldesbw.github.io/Modulo-01-MediaPipe/)

## Cómo jugar

1. Abre el sitio por HTTPS en un navegador con cámara e Internet. Pulsa **Activar cámara** y concede el permiso.
2. Pulsa **Nueva jugada**. Mantén un puño para piedra, la palma abierta para papel o el índice y medio para tijera hasta que termine la cuenta de 3 segundos.
3. El computador selecciona su jugada al azar. El resultado actualiza el marcador. **Reiniciar partida** devuelve los tres contadores a cero.

Los puntos de la mano y sus conexiones se dibujan sobre la cámara. La clasificación mide la flexión de los dedos a partir de los 21 landmarks del Hand Landmarker. Las rondas sin un gesto estable se pueden repetir. El video se procesa en el navegador.

## Ejecutar en local

Sirve esta carpeta como un sitio estático. Si tienes Python, ejecuta `python -m http.server 8000` y abre `http://localhost:8000/`. GitHub Pages publica desde `main` y `/ (root)`.

Se usa MediaPipe Tasks Vision 0.10.21 y su modelo Hand Landmarker. [Documentación de Google AI Edge](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker?tab=Web)

## Concepto y objetivo

Explorar una interfaz natural que convierte la postura de los dedos en una elección discreta y muestra el resultado en el mismo flujo.

Ejercicio del módulo de visión computacional. Para una persona con webcam, conexión a Internet y un navegador con soporte de cámara, en una demostración corta de aula.

## Tecnologías y recursos

- HTML, CSS y JavaScript. MediaPipe Tasks Vision 0.10.21 y modelo Hand Landmarker float16 1, con JavaScript y WASM desde jsDelivr y modelo desde Google.
- getUserMedia para video sin audio, Canvas 2D para dibujar el seguimiento, requestAnimationFrame para refrescar la vista y GitHub Pages para la publicación HTTPS.

## Código y lógica

- El detector trabaja en modo VIDEO y sigue una mano. handGesture analiza los 21 puntos y distingue la flexión de índice, medio, anular y meñique. Usa coordenadas 3D cuando están disponibles.
- El bucle evita repetir fotogramas. finishRound comprueba que haya seguimiento reciente y que el gesto haya durado al menos 160 ms. outcome calcula el resultado frente a la elección aleatoria.

## Flujo de funcionamiento

```mermaid
flowchart TD
  E0["Webcam con permiso"]
  E1["21 puntos de la mano"]
  E2["Clasificación de los dedos"]
  E3["Ronda y resultado"]
  E0 --> E1 --> E2 --> E3
```

## Proceso de desarrollo

1. El código integra la cámara, el dibujo de puntos, la clasificación de gestos y el ciclo de juego. La cuenta regresiva y el requisito de estabilidad permiten preparar la mano antes de validar.
2. La entrega publica esos elementos en un solo HTML. La versión guardada incluye repetición de la ronda ante ausencia o pérdida de seguimiento y reinicio del marcador.

## Registro y evidencias

- [Ver video demostrativo de Cachipún](https://ambrosiovaldesbw.github.io/Miportafolio/videos/demostracion-cachipun.mp4) · Grabación del juego con una entrada de cámara de prueba. Los puntos de la mano, los gestos Piedra y Papel y los resultados de las rondas proceden de la aplicación. [Muestra de puño](https://storage.googleapis.com/mediapipe-assets/fist.jpg) y [muestra de palma](https://storage.googleapis.com/mediapipe-assets/right_hands.jpg) de MediaPipe.

Faltan bocetos de iteración y un registro verificable de pruebas formales de usuario.

## Resultado y aprendizajes

Hacer visibles los puntos y el gesto estimado ayuda a entender por qué una ronda se valida o debe repetirse. La luz y el encuadre condicionan la lectura.
