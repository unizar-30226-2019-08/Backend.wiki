# Función de Login y creación de index del sistema

### URL: /index
###  Método de petición: POST,GET

## Descripción
Funcón que muestra la página principal del sistema mostrando la información del usuario y de los productos en caso de estar registrado más relevante.

## Parámetros de la petición
### Body

| Clave            | Descripción                                                                      |
|------------------|----------------------------------------------------------------------------------|
| token            | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| ultimo_indice    | Recibe el último indice que se utilizó para la paginación.                       |
| elementos_pagina | Numero de elementos que se desea devolver en la respuesta.                       |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición

### Error 500 
Error interno de servidor or cualquier circunstancia durante la ejecucción de la función.
#### Movil:

```
Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


#### Web
En caso de web devuelve un render a index con los siguientes parámetros:

##### Si el usuario está logueado:

```
render(request, 'bookalo/index.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(user).data, 'productos_favoritos':serializer_favs.data, 'productos': serializer.data})
``` 

```
{
'loggedin': True, 
'informacion_basica' : Serialización del usuario, 
'productos_favoritos': Serialización de los productos favoritos del usuario. 
'productos': []
}
```
- 'informacion basica':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


##### Si el usuario no está logueado:
```
render(request, 'bookalo/index.html', {'loggedin': False, 'productos': serializer.data})
``` 
```
{
'loggedin': True,  
'productos': []
}
```

### 200 OK

En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.

#### Movil
En caso móvil devolvera una respuesta con los siguientes parametros:
```
Response({'productos': serializer.data}, status=status.HTTP_200_OK
```

```
{
'productos': Serialización de productos
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

#### Web
En caso de web se devolverá la siguiente información:
- Si el usuario está logueado:
```
render(request, 'bookalo/index.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(user).data, 'productos_favoritos':serializer_favs.data, 'productos': serializer.data})
```
```
{'loggedin': True, 
'informacion_basica' : Serialización de un usuario
'productos_favoritos': Serialización de los productos favoritos asociados a un usuario 
'productos': Serialización de los productos paginados adecuadamente
}
```


- Si el usuario no está logueado:

```
render(request, 'bookalo/index.html', {'loggedin': False, 'productos': serializer.data})
```

```
{
'loggedin': False, 
'productos': Serialización de los productos asociados.
}
```
- 'informacion basica':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)