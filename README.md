# 42 Madrid · Proyectos en C

Proyectos que hice en [42 Madrid](https://www.42madrid.com/), una escuela de programación sin clases ni profesores: se aprende resolviendo proyectos y revisando el código entre estudiantes.

## Proyectos

| Proyecto | Qué es | Qué practiqué |
| --- | --- | --- |
| [so_long](./so_long) | Juego 2D con mapas, coleccionables y salida | Gráficos con MLX42, validación de mapas, búsqueda de caminos |
| [push_swap](./push_swap) | Ordena números usando dos pilas y pocas operaciones | Algoritmos, estructuras de datos |
| [minitalk](./minitalk) | Chat cliente-servidor mediante señales Unix | Procesos, señales, operaciones con bits |
| [ft_printf](./ft_printf) | Mi versión de `printf` | Funciones variádicas, conversión de números |
| [get_next_line](./get_next_line) | Lee un archivo línea a línea | Descriptores, buffers, variables estáticas |
| [libft](./libft) | Mi biblioteca de funciones en C | Punteros, cadenas, memoria dinámica |

## Cómo probarlos

Cada carpeta es independiente y su README explica cómo compilarla. Hacen falta `make` y un compilador de C.

```sh
git clone https://github.com/Barbafebles/42-course.git
cd 42-course/push_swap
make
./push_swap 3 2 1
```

Las pruebas automáticas de `libft` (`ft_calloc`), `ft_printf` y `get_next_line` funcionan en Linux y macOS:

```sh
python3 tests/regression.py
```

Los ejercicios de la prueba de acceso están en [42m-piscine](https://github.com/Barbafebles/42m-piscine).
