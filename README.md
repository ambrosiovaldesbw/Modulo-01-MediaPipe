# Piedra, papel o tijera · MediaPipe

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
