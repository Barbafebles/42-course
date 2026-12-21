# ft_printf

Mi versión de `printf`. Admite `%c`, `%s`, `%p`, `%d`, `%i`, `%u`, `%x`, `%X` y `%%`, y devuelve el número de caracteres escritos. No admite anchura, precisión ni flags.

## Uso

```sh
make    # genera libftprintf.a
cc -I. ejemplo.c libftprintf.a -o ejemplo
```

```c
#include "ft_printf.h"

int	main(void)
{
	ft_printf("%s tiene %d puntos (0x%x)\n", "Ana", 42, 42);
	return (0);
}
```

## Qué aprendí

- Funciones con un número variable de argumentos (`va_list`).
- Convertir números a decimal y hexadecimal con recursión.
- Portabilidad: `va_list` se pasa por puntero para que funcione igual en Intel y en Apple Silicon.
