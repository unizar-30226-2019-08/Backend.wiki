# Función para encontrar los productos que sean vendidos por el usuario.

### URL: /api/get_user_products
###  Método de petición: POST,GET



## Descripción
Función que devuelve la lista de productos que está vendiendo el usuario en la aplicación.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| uid | UID del usuario del que se quiere hacer 'fetch' de las valoraciones. Opcional: si no está, se tratarán de coger las valoraciones del usuario que ha realizado la petición |
| ultimo_indice | Ultimo índice que utilizó la aplicación para la paginación. Opcional: Si no se encuentra el parámetro se considera que no se utiliza paginación |
| elementos_pagina | Número de elementos que se esperan por página de productos. Opcional: Si no se encuentra el parámetro se considera que no se utiliza paginación |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |



###  Resultados Movil


### Error 400
En caso de que el método de petición no exista el token. En el caso de movil, se lanzará este error cuando no se encuentren ni el token ni el campo uid dentro de la petición.

### Error 404
En caso de que no se encuentre el producto deseado.


#### 200 OK
Devuelve un diccionario JSON con la serión de una lista de productos de la siguiente manera
```
{
'productos': Serialización de productos
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)



###  Resultados Web
* **No se ha encontrado el producto o ha ocurrido un erro interno en el sistema**: Ha habido algún error en los parametros y no se ha podido procesar los datos adecuadamente.
* * **Si el usuario está identificado en el sistema**: Devuelve un render a 'index.html' con los siguientes parámetros:
```
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos ver ProductoSerializerList, 
'productos': []
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- informacion_basica: [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)`

* * **Si el usuario no está identificado en el sistema**: Devuelve  un render a 'index.html' con los siguientes parámetros:

```
{
'loggedin': logged, 
'productos': []
}
``` 

* **Petición correcta**: Se ha realizado la petición correctamente la petición y se devuelve un render a 'enventa.html'

* * **Si el usuario está identificado en el sistema** 
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos ver ProductoSerializerList, 
'productos': Devuelve una serialización de productos. Ver ProductoSerializer
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- informacion_basica: [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

* * **Si el usuario no está identificado en el sistema** 
```
{
'loggedin': False,
 'productos': serializer.data
}
```
- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)`

