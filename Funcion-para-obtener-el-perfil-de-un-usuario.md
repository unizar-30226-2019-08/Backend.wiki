# Función de obtención del perfil de usuario

### URL: /api/get_user_profile
###  Método de petición: POST,GET

## Descripción
Función que devuelve todo el perfil de un usuario, incluyendo sus productos y sus valoraciones.

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: Uid almacenado en la base de datos del usuario del que se quiere ver el perfil.

## Hace uso de:
- Módulo funciones_usuario : usuario_login,check_userlogged_in,usuario_getvaloraciones
- Módulo productos: ProductosFavoritos
- Módulo serializers : UserSerializer,ProductoSerializerList, ProductosFavoritos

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