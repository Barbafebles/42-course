# libft

Mi primera biblioteca en C: reescribe funciones estándar (`strlen`, `memcpy`, `atoi`, `calloc`…) y añade utilidades propias como `ft_split`, `ft_strjoin` o `ft_itoa`. La reutilizo en `minitalk`, `push_swap` y `so_long`.

## Uso

```sh
make    # genera libft.a
cc -I. ejemplo.c libft.a -o ejemplo
```

`ejemplo.c` es tu propio programa, con `#include "libft.h"`.

## Qué aprendí

- Punteros y memoria dinámica: reservar, copiar y liberar sin fugas.
- Casos límite de las cadenas en C.
- Crear una biblioteca estática con `make`.
