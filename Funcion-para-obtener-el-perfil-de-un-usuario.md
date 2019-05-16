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

## Retorno de la petición Web y Móvil


### Token vacío y uid vacio
Devuelve una redirección al index

```
redirect('/')
```

### Hay token pero uid vacio
* El usuario está logueado.
Devuelve un render a la página 'perfilusuario' con los siguientes parámetros.

```
{
{'loggedin': True, 
'informacion_basica' : Serialiazación de usuario,
'productos_favoritos': Serialización de productos favoritos, 
'productos' : Serialización de productos del usuario, 
'valoraciones': Serialización de valoraciones de usuario
'coincidentUser': True 
}
```
- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'valoraciones': [ValidacionEstre
llaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)
* El usuario no está logueado:
Devuelve una respuesta  al página anterior con los siguientes parámetros.
``` 
{
'loggedin': False, 
'error' : 'El usuario no tiene sesión iniciada.'
}
```

#### Ha fallado algo durante la ejecución 
Devuelve una respuesta a la página anterior con los siguientes parámetros:

```
{
'loggedin': False, 
'error' : 'El usuario no tiene sesión iniciada.'
}
```
###  Existe uid pero no hay token

#### Existe el usuario en el sistema

```
render(request, 'bookalo/perfilusuario.html', {'loggedin': logged_in, 'informacion_basica' : UserProfileSerializer(fetch_user2).data,'productos' : serializer.data, 'valoraciones': usuario_getvaloraciones(fetch_user2.uid,-1,-1), 'coincidentUser': False})
```

``` 
{
{'loggedin': True, 
'informacion_basica' : Serialiazación de usuario,
'productos_favoritos': De productos favoritos, 
'productos' : Serialización de productos del usuarui, 
'valoraciones': Serialización de valoraciones de usuario paginadas
'coincidentUser': False 
}
```

- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'valoraciones': [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)
 

#### No existe el usuario en el sistema

```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': logged_in, 'error' : 'El usuario no ha sido encontrado.'})
```

``` 
{
'loggedin': error, 
'error' : 'El usuario no ha sido encontrado.'
}
``` 


### 200 OK
En caso de que se hayan recuperado los datos del perfil del usuario pasado como parámetro pasado como 'uid'. Devolverá los siguientes datos:
#### Existe el usuario en el sistema

```
return render(request, 'bookalo/perfilusuario.html', {'loggedin': logged_in, 'informacion_basica' : UserProfileSerializer(fetch_user2).data ,'productos_favoritos':serializer_favs.data, 'productos' : serializer.data , 'valoraciones': usuario_getvaloraciones(user_uid,-1,-1),'coincidentUser': False})
```

``` 
{
'loggedin': logged_in, 
'informacion_basica' : Serialización del segundo usuario ,
'productos_favoritos': Serialización de productos favoritos, 
'productos' : Serialización de productosa , 
'valoraciones': Serialización de valoraciones,
'coincidentUser': False}
```

- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'valoraciones': [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)

#### No existe el usuario en el sistema

```
 HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': logged_in, 'error' : 'El usuario no ha sido encontrado.'})
```

``` 
{
'loggedin': error, 
'error' : 'El usuario no ha sido encontrado.'
}