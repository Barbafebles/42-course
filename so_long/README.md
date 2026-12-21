# so_long

Juego 2D en C con temática de carreras: recoge todos los cascos y llega a la salida.

![Partida de so_long: un coche de Fórmula 1 entre gradas, con cascos por recoger y la meta](./captura.png)

## Uso

Necesitas `make`, `cmake` y un compilador de C. El sistema operativo se detecta solo y, si no tienes GLFW, se descarga al compilar.

```sh
make
./so_long Maps/lady.ber
```

Muévete con `WASD` o las flechas y cierra con `Esc`. Ejecuta el juego desde esta carpeta para que encuentre las imágenes.

## Mapas

Son archivos `.ber` de texto: `1` muro, `0` suelo, `P` jugador, `C` coleccionable y `E` salida. Antes de empezar se comprueba que el mapa sea rectangular, esté cerrado y se pueda completar. En [`Maps/`](./Maps) hay mapas válidos y otros con errores para probar la validación.

## Qué aprendí

- Dibujar y gestionar el teclado con [MLX42](https://github.com/codam-coding-college/MLX42), incluida en el repositorio.
- Comprobar con una búsqueda de caminos si un mapa tiene solución.
- Dividir un programa en módulos y gestionar errores.
