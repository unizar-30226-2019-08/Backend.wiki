# Función de serialización de un usuario
Se encarga de la transformación de un usuario a formato texto.
## Campos
```
{
'uid': Identificador único de usuario que viene determinado por el token Firebase
'nombre': Cadena de caracteres que define el nombre de un usuario,viene determinado tras el login social
'ciudad: Cadena de caracteres que representa la ciudad en la que se ubica un usuario
'conectado':  Designa la ultima conexión de un usuario.
'imagen_perfil': Cadena de caracteres que designa el path a una imagen
'media_valoraciones' Decimal que representa la media de valoraciones de un usuario
}
```
## Funciones útiles
- getConectado(usuario) : Devuelve verdad si y solo sí la última conexión fue en los últimos cinco minutos.
- getCiudad(usario): Devuelve una cadena de texto que indica la ciudad más proxima al usuario.

