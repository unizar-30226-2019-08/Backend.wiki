# Función de obtención del perfil de usuario

### URL: /api/get_user_profile
###  Método de petición: POST,GET

## Descripción
Función que devuelve todo el perfil de un usuario, incluyendo sus productos y sus valoraciones.



## Parámetros de la petición
### Body:
| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| token | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| uid   | Uid almacenado en la base de datos del usuario del que se quiere ver el perfil.                     |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición

### Token vacío
Devuelve una respuesta a la página anterior con los siguientes parámetros:

```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': False, 'error' : 'El usuario no se ha encontrado.'})
```

```
{
'loggedin': False,
'error' : 'El usuario no se ha encontrado.'
}
```

### El usuario no está logueado.
Devuelve un render a la página 'index' con los siguientes parámetros.
```
render(request, 'bookalo/index.html', {'loggedin': False, 'error' : 'No ha iniciado sesión'})
```
```
{
'loggedin': False,
'error' : 'No ha iniciado sesión'
}
```
### Ha fallado algo durante la ejecución 
```
render(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : [],'productos' : [], 'valoraciones': []}
```
Devuelve un render a la página 'perfilUsuario' con los siguientes parámetros:
```
{
'loggedin': True, 
'informacion_basica' : [],
'productos' : [],
'valoraciones': []
}
```
### No se ha mandado el parámetro 'uid'
Devuelve un render a 'perfilusuario' con sus productos favoritos en los siguientes parámetros:
```
render(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(fetch_user).data , 'productos_favoritos':serializer_favs.data, 'productos' : ProductosFavoritos(token).data , 'notificaciones':notif_serializer, 'valoraciones': usuario_getvaloraciones(fetch_user.uid), 'coincidentUser': True })
```

```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'productos' : Devuelve una serialización de los productos favoritos del usuario. Ver ProductoSerializerList,
'notificaciones' : Devuelve una serializacion de las notificaciones del usuario. Ver NotificacionSerializer
'valoraciones': Devuelve una serialización de las valoraciones de un usuario. ValidacionEstrellaSerializer, 
'coincidentUser': True 
}
```

- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'valoraciones': [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)
- 'notificaciones': [NotificacionSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Notificaciones-serializer)

### 200 OK
En caso de que se hayan recuperado los datos del perfil del usuario pasado como parámetro pasado como 'uid'. Devolverá los siguientes datos:
```
render(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(fetch_user2).data , 'productos_favoritos':serializer_favs.data, 'productos' : serializer.data , 'valoraciones': usuario_getvaloraciones(user_uid), 'coincidentUser': False})
```
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'productos' : Devuelve una serialización de los productos favoritos del usuario. Ver ProductoSerializerList,
'valoraciones': Devuelve una serialización de las valoraciones de un usuario. ValidacionEstrellaSerializer, 
'coincidentUser': True 
}

```

- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'valoraciones': [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)