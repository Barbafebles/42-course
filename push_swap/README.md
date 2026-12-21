# push_swap

Ordena una lista de enteros usando dos pilas y un conjunto limitado de operaciones, con el menor número de movimientos posible.

## Uso

```sh
make
./push_swap 3 2 1
```

El programa imprime las operaciones (`sa`, `pb`, `ra`…), no la lista ordenada. Para comprobar que la ordenan bien se usa el *checker* de 42:

```sh
ARGS="4 67 3 87 23"
./push_swap $ARGS | ./checker_Mac $ARGS    # en Linux, ./checker_linux
```

Responde `OK` si la lista queda ordenada.

## Resultados

Una ejecución con números aleatorios en cada tamaño, todas validadas con el checker:

| Números | Movimientos |
| ---: | ---: |
| 5 | 8 |
| 100 | 644 |
| 500 | 5779 |

## Qué aprendí

- Pilas y listas enlazadas en C.
- Comparar algoritmos por su número de operaciones.
- Validar argumentos: duplicados, valores fuera de rango y texto no numérico.
