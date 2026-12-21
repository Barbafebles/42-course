# get_next_line

Función que devuelve la siguiente línea de un archivo cada vez que se llama, y `NULL` al terminar. Lee en bloques de `BUFFER_SIZE` bytes. Está pensada para leer un archivo a la vez.

## Uso

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int	main(void)
{
	int		fd = open("texto.txt", O_RDONLY);
	char	*line;

	while ((line = get_next_line(fd)))
	{
		printf("%s", line);
		free(line);
	}
	close(fd);
	return (0);
}
```

```sh
cc -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c -o gnl
./gnl
```

## Qué aprendí

- Leer con `read` y descriptores de archivo.
- Conservar datos entre llamadas con una variable estática.
- Liberar la memoria también cuando algo falla.
