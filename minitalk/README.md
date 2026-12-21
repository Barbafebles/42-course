# minitalk

Un cliente envía texto a un servidor usando solo dos señales Unix, `SIGUSR1` y `SIGUSR2`: cada señal es un bit del mensaje.

## Uso

```sh
make
./server                       # muestra su PID
./client <PID> "Hola 42"       # en otra terminal
```

El servidor imprime el mensaje y el cliente muestra cuántos bytes se recibieron. Para cerrar el servidor, `Ctrl+C`.

## Qué aprendí

- Comunicación entre procesos con señales.
- Codificar y reconstruir caracteres bit a bit.
- Sincronizar emisor y receptor con confirmaciones.
