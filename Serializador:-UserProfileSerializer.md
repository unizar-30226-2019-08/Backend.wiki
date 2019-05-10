# Función de serialización del Perfil de un usuario.
Se encarga de la transformación del perfil de un usuario a formato JSON.
## Campos
```
{
'uid':  Identificador único de usuario que viene determinado por el token Firebase.
'nombre': Cadena de caracteres que designa el nombre de un usuario.
'imagen_perfil': Cadena de caracteres que designa el path a un archivo multimedia.
'media_valoraciones': Decimal que represeta la valoración media de un usaurio.
'esta_baneado': Verdad si y solo sí el usuario se encuentra baneado.
'notificaciones': Contiene una serialización de las notificaciones del usuario.
'producto_del_usuario': Continene una serialización de los productos de un usuario.
'productos_favoritos': Contiene una seialización de productos con los productos favoritos de un usuario.
}
```
- 'producto_del_usuario':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- med
- 'productos_favoritos':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'notificaciones':[NotificacionesSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Notificaciones-serializer)
## Funciones útiles
- get_productos_favoritos(Objeto): Devuelve los productos favoritos de un usuario.
- get_notificaciones(Objeto): Devuelve las notificaciones de un usuario.
