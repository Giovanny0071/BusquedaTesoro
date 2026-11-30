# Búsqueda del tesoro

Juego de consola en Python en el que el jugador busca un diamante oculto en un tablero. Antes de jugar, debe iniciar sesión, elegir una dificultad y establecer el máximo de intentos. El administrador puede consultar el historial y las estadísticas de la sesión.

## Requisitos

- Python 3.10 o posterior.
- Git, si vas a clonar el repositorio.
- Matplotlib, que se instala desde `requirements.txt` para mostrar los gráficos.

## Instalación

### 1. Descargar el proyecto

Clona el repositorio y entra en la carpeta del proyecto:

```bash
git clone https://github.com/Giovanny0071/BusquedaTesoro.git
cd BusquedaTesoro
```

Para usar la rama de desarrollo, ejecuta `git switch Dev`. También puedes descargar el ZIP desde GitHub, descomprimirlo y abrir una terminal en la carpeta que contiene `main.py`.

### 2. Crear un entorno virtual e instalar las dependencias

**Windows (PowerShell)**

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS o Linux**

```bash
python3 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

## Configuración de usuarios

Comprueba que `usuarios.txt` está en la misma carpeta que `main.py`. Si el archivo falta, créalo. Escribe una cuenta por línea, sin encabezado, con el formato `nombre;contraseña;rol`.

Ejemplo con dos cuentas de prueba:

```text
ana;AnaPrueba23;Usuario
admin;AdminPrueba59;Administrador
```

Respeta las mayúsculas de los roles. Usa contraseñas ficticias para las cuentas de prueba.

## Ejecución

Ejecuta el comando correspondiente desde la carpeta que contiene `main.py`.

**Windows (PowerShell)**

```powershell
.\.venv\Scripts\python.exe main.py
```

**macOS o Linux**

```bash
./.venv/bin/python main.py
```

En el menú inicial, selecciona **Iniciar sesión** e introduce el nombre y la contraseña de una cuenta de `usuarios.txt`.

## Cómo jugar

1. Selecciona **Iniciar nueva partida**.
2. Elige la dificultad y un máximo de intentos mayor que cero.
3. Introduce la fila y la columna de la casilla que quieres comprobar. Las coordenadas empiezan en `0`. En un tablero de 5 × 5, los índices válidos van del `0` al `4`.
4. Tras cuatro intentos fallidos, el juego ofrece la opción de pedir una pista. La pista indica si la casilla seleccionada está cerca o lejos del tesoro y tiene en cuenta las casillas vecinas en horizontal, vertical y diagonal.
5. La partida termina al encontrar el tesoro, al agotar los intentos o al confirmar que quieres abandonar.

| Dificultad | Tamaño del tablero |
| --- | --- |
| Fácil | 5 × 5 |
| Normal | 8 × 8 |
| Difícil | 10 × 10 |

## Historial y estadísticas

El administrador puede consultar el historial de las partidas finalizadas y ver su tablero con la posición del tesoro. El apartado de estadísticas incluye el recuento de partidas e intentos, el porcentaje de victorias y dos gráficos: partidas ganadas y perdidas, y partidas por dificultad.

Las partidas y las estadísticas se guardan en memoria durante la ejecución. Al cerrar el programa, esos datos se pierden.

## Registro de eventos

La aplicación escribe los eventos en `registro.log`, en la carpeta desde la que se ejecuta. Cada entrada incluye la fecha, la hora y el nombre de usuario cuando corresponde. El fichero se conserva entre ejecuciones.

