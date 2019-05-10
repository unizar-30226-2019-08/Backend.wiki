# Función de serialización de un usuario
Se encarga de la transformación de un usuario a formato JSON.
## Campos
```
{
    'uid': Identificador único de usuario que viene determinado por el token Firebase
    'nombre': Cadena de caracteres que define el nombre de un usuario,viene determinado tras el login social
    'ciudad: Cadena de caracteres que representa la ciudad en la que se ubica un usuario
    'conectado':  Designa la ultima conexión de un usuario.
    'imagen_perfil': Cadena de caracteres que designa el path a una imagen
    'media_valoraciones': Decimal que representa la media de valoraciones de un usuario
    'numValoraciones': Número que indica la cantidad de veces que el usuario ha sido valorado
    'ultima_conexion': Fecha de la última conexión (u hora de la última petición realizada por este usuario) del usuario
}
```
## Funciones útiles
Conjunto de funciones para la definición de los campos
- get_conectado(usuario) : Devuelve verdad si y solo sí la última conexión fue en los últimos cinco minutos.
- get_ciudad(usario): Devuelve una cadena de texto que indica la ciudad más proxima al usuario.
- get_numValoraciones: Devuelve un entero que indica el número de veces que el ususario ha sido valorado.

