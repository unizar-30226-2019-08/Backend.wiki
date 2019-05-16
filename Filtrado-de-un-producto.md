# Función para encontrar los productos que coincidan con la búsqueda del usuario

### URL: /api/filter_product
###  Método de petición: POST

## Descripción
Función que devuelve la lista de productos que coinciden con la búsqueda que ha realizado el usuario en la aplicación.

## Parámetros de la petición
### Body:
| Clave               | Descripción                                                                                         |
|---------------------|-----------------------------------------------------------------------------------------------------|
| token               | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| tags                | Palabras clave introducidas por el usuario para buscar los tag de un producto.                      |
| latitud             | Decimal que describe la latitud a la cual se encuentra el usuario                                   |
| logitud             | Decimal que describe la longitud a la cual se encuentra el usuario.                                 |
| precio_minimo       | Entero que describe el precio mínimo para filtrar el producto.                                      |
| precio_maximo       | Entero que describe el precio máximo para filtrar el producto.                                      |
| busqueda            | String que designa el nombre a buscar.                                                              |
| calificacion_minima | Decimal que describe la calificación mínima asociada al usuario que vende el producto.              |
| ultimo_indice       | Contiene el ultimo índice de paginación                                                             |
| elementos_pagina    | Contiene el numero de elementos que se desea mostrar                                                |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |



###  Resultados Movil

#### Error 400
En caso de que el método de petición no sea POST o que haya habido algún problema al encontrar los diferentes campos y crear el objeto de filtrado.

#### Error 500
En caso de que haya habdo algún error interno en las funciones de filtrado o de creación del objeto que sea interno del sistema.

#### 200 OK
Devuelve un diccionario JSON con la serión de una lista de productos de la siguiente manera
```
{
'productos': Serialización de productos
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)



###  Resultados Web
* **Error en la creación de la biblioteca**: Se han enviado incorrectamente los parámetros o el sistema no ha sido capaz de procesarlos.Devuelve un redirect a la página de index.
```
redirect('/')
```

* **Ha ocurrido un error interno en el sistema**: Ha saltado una situación excepcional en el sistema
* * Si el usuario está identificado en el sistema: Devuelve un render a 'index.html' con los siguientes parámetros:

```
{
'loggedin': True, 
'informacion_basica' : UserProfileSerializer(user).data , 
'productos_favoritos': Serialización de productos, 
'productos': [],
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


* * **Si el usuario no está identificado en el sistema**: Devuelve un render a 'index.html' con los siguientes parámetros:
```
{
'loggedin': logged,
'productos': []
}
```
* **Petición correcta:** Devuelve un render a index con los siguientes 'index.html' con parámetros:

* * **El usario se encontraba identificado en el sistema**: Petición correcta y usuario identificador devuelve un diccionario de datos con los siguientes parámetros :

```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que realiza la petición. Ver UserSerialzieProfile, 
'productos_favoritos': Devuelve una serialización de productos favoritos. 
'productos': Devuelve una serialización de producto.
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no. 
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_avoritos':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


* * **El usuario no se encontraba identificado en el sistema** : Se ha realizado una petición a la función con un usuario que no se encontraba identificado devuelve el siguiente diccionario de datos:

```
{'loggedin': False, 
'productos': Devuelve una serialización de producto.
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)


