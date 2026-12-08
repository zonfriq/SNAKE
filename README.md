![SNAKE: tablero del juego de escritorio](https://raw.githubusercontent.com/zonfriq/zonfriq/d0674320baa77bd6dd269ae9efeffa39ccdb4d64/docs/portadas/snake.webp)

# SNAKE

Un juego de escritorio hecho con Python y Pygame. Mové la serpiente por el tablero, comé para crecer y tratá de superar tu récord. La velocidad aumenta con el puntaje. Si chocás con un borde o con tu propio cuerpo, termina la partida.

## Instalar y jugar en Windows

Desde este repositorio:

1. Instalá **Python 3** y cloná este repositorio, o descargalo desde **Code → Download ZIP** y descomprimilo.
2. Abrí PowerShell en la carpeta descomprimida.
3. Ejecutá `py -m pip install -r requirements.txt` para instalar Pygame.
4. Ejecutá `py snake_google.py` para abrir el juego.

Si Windows no reconoce `py`, probá con `python`. No hace falta configurar una base de datos para jugar. El ejecutable de Windows no se distribuye aquí: el juego se abre desde el código Python.

## Controles y récord

- **Flechas o WASD:** mover la serpiente.
- **Espacio:** pausar o reanudar.
- **Botón de sonido:** activar o silenciar el audio desde el tablero.

El mejor puntaje se guarda en `record.txt`, en la carpeta del juego.

## Qué incluye este repositorio

- [`snake_google.py`](snake_google.py): código del juego de escritorio.
- [`snake.ico`](snake.ico): icono del juego.
- [`requirements.txt`](requirements.txt): dependencias para jugar.
- [`crear_bd_snake.sql`](crear_bd_snake.sql): esquema vacío de MySQL para el historial opcional.

## Historial en MySQL (opcional)

Si solo querés jugar, no necesitás este paso. Para guardar partidas en MySQL, instalá `mysql-connector-python` (`py -m pip install mysql-connector-python`), ejecutá `crear_bd_snake.sql` con una cuenta administradora y usá una cuenta local con permisos de lectura y escritura en `snake_google.resultados`. Configurá `SNAKE_DB_USER` y `SNAKE_DB_PASSWORD` en tu entorno, sin poner tus credenciales en el código. Podés cambiar `SNAKE_DB_HOST` y `SNAKE_DB_PORT` (por defecto `localhost:3307`).

Si el juego no abre, comprobá que estés ejecutando los comandos desde la carpeta en que están `requirements.txt` y `snake_google.py`, y que instales Pygame con el mismo intérprete que usás para abrir el juego.

## Documentación

[Ver la guía de instalación y uso (PDF)](documentacion.pdf)
