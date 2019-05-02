# Función de obtención del perfil de usuario

### URL: /api/get_user_profile
###  Método de petición: POST,GET

## Descripción
Función que devuelve todo el perfil de un usuario, incluyendo sus productos y sus valoraciones.

|             | Entrada | Salida: No hay token                                                                                                          | Salida: No hay UID                                                                                                                                                                                                                                                 | Salida: Hay UID                                                                                                                                                                                                                                                     |
|-------------|:-------:|-------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|             | token   |                                                                                                                               |                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                     |
|             | uid     |                                                                                                                               |                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                     |
| logueado    |         |  HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': False, 'error' : 'El usuario no se ha encontrado.'} |  render(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos': Productos_favoritos, 'productos' : ProductosFavoritos , 'valoraciones': valoraciones estrella, 'coincidentUser': True }) | ender(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos':Productos_otro_usuario, 'productos' : Productos , 'valoraciones': valoreaciones, 'coincidentUser': False}) |
| no logueado |         | HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': False, 'error' : 'El usuario no se ha encontrado.'}) |  render(request, 'bookalo/index.html', {'loggedin': False, 'error' : 'No ha iniciado sesión'}                                                                                                                                                                      | render(request, 'bookalo/index.html', {'loggedin': False, 'error' : 'No ha iniciado sesión'})                                                                                                                                                                       |
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- Producto: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- Información_basica:[UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- valoraciones: [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: Uid almacenado en la base de datos del usuario del que se quiere ver el perfil.

## Valores  de la petición

### Token vacío
Devuelve una respuesta a la página anterior con los siguientes parámetros:
```
{
'loggedin': False,
'error' : 'El usuario no se ha encontrado.'
}
```

### El usuario no está logueado.
Devuelve un render a la página 'index' con los siguientes parámetros.
```
{
'loggedin': False,
'error' : 'No ha iniciado sesión'
}
```
### A fallado algo durante la ejecución 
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
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'productos' : Devuelve una serialización de los productos favoritos del usuario. Ver ProductoSerializerList,
'valoraciones': Devuelve una serialización de las valoraciones de un usuario. ValidacionEstrellaSerializer, 
'coincidentUser': True 
}
```
### 200 OK
En caso de que se hayan recuperado los datos del perfil del usuario pasado como parámetro pasado como 'uid'. Devolverá los siguientes datos:
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'productos' : Devuelve una serialización de los productos favoritos del usuario. Ver ProductoSerializerList,
'valoraciones': Devuelve una serialización de las valoraciones de un usuario. ValidacionEstrellaSerializer, 
'coincidentUser': True 
}

```