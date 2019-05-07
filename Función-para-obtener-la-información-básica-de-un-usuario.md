# Función que encuentra y devuelve la información básica de un usuario (exclusiva de móvil).

### URL: /api/get_basic_info
###  Método de petición: POST



## Descripción
Función que devuelve la información básica del usuario indicado por un UID o del propio usuario, como es la ciudad, la última conexión, o el nombre.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| uid | UID del usuario del que se quiere hacer 'fetch' de las valoraciones. Opcional: si no está, se tratarán de coger las valoraciones del usuario que ha realizado la petición |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

### Error 400
En caso de que el campo 'uid' estuviera vacío y no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido. 

### Error 404
En caso de que no se encuentre el usuario seleccionado.

### 200 OK
En caso de que se encuentre el usuario correspondiente que se están pidiendo. Además se devolverá un diccionario JSON con el siguiente aspecto:

```
{
    'uid': Identificador único de usuario que viene determinado por el token Firebase
    'nombre': Cadena de caracteres que define el nombre de un usuario,viene determinado tras el login social
    'ciudad: Cadena de caracteres que representa la ciudad en la que se ubica un usuario
    'conectado':  Designa la ultima conexión de un usuario.
    'imagen_perfil': Cadena de caracteres que designa el path a una imagen
    'media_valoraciones': Decimal que representa la media de valoraciones de un usuario
    'ultima_conexion': Fecha de la última conexión (u hora de la última petición realizada por este usuario) del usuario
}
```
