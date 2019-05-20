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

### Resultados Movil

#### Error 500 
Error interno de servidor or cualquier circunstancia durante la ejecucción de la función.

#### 200 OK
Devuelve una serialización de un producto
```
{'productos': Serialización de productos}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

### Resultados web:
Devuelve una petición a 'index.html' con los siguientes parámetros:

- **Error interno con usuario logueado en el sistema** : El sistema ha encontrado algun tipo de problema a la hora de encontrar al mostrar productos:

```
{
'loggedin': True, 
'informacion_basica' : Serialización del usuario, 
'productos_favoritos': Serialización de los productos favoritos del usuario. 
'productos': []
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
}
```
- 'informacion basica':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


- **Error interno con el usuario sin identificar** : El sistema ha encontrado algun tipo de problema a la hora de encontrar al mostrar productos:
```
{
'loggedin': False, 
'productos': serializer.data
}
```

- **200 OK con el usuario logueado en el sistema** : El sistema ha encontrado los productos asociados a él.
```
{'loggedin': True, 
'informacion_basica' : Serialización de un usuario
'productos_favoritos': Serialización de los productos favoritos asociados a un usuario 
'productos': Serialización de los productos paginados adecuadamente
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
'ultimo_indice_anterior': Entero que representa el último índice usado en la paginación anterior.
'ultimo_indice_siguiente': Entero que representa el último índice a usar en la paginación siguiente.
'tope': Booleano que indica si se ha sacado el último producto mediante paginación o no.
}
```
- 'informacion basica':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


- **200 OK con el usuario sin identificarwn el sistema** : El sistema no ha encontrado al usuario idenficacod con el token *token*.
```
{
'loggedin': False, 
'productos': Serialización de los productos asociados.
'ultimo_indice_anterior': Entero que representa el último índice usado en la paginación anterior.
'ultimo_indice_siguiente': Entero que representa el último índice a usar en la paginación siguiente.
'tope': Booleano que indica si se ha sacado el último producto mediante paginación o no.
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

