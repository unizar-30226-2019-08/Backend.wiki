# Función para mostrar la vista inicial de la aplicacion con los productos

### URL: /generic_product_view
###  Método de petición: POST,GET

## Descripción
Función que devuelve la lista de productos ordenados según los likes que tengan, para la vista inicial de la aplicación.



## Parámetros de la petición

| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| token | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| id    | Identificador de un producto almacenado                                                             |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |


## Valores de retorno de la petición

## Resultados Móvil



### Error 404
En caso de que no se encuentre el producto que se ha especificado mediante el id.

### Error 500 
En caso de que haya habido algún error interno identificando al usuario o buscando el producto.

### 200 OK
En caso de que el producto haya sido adecuadamente encontrado y el usuario se haya podido identificar.

```
{'producto': Devuelve un producto serializado}
```
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)


## Resultados Web

### Render a la página 'productodetallado.html' . Posibles mensajes:
* **'No se ha encontrado el producto':**
    ha habido algún problema buscando el producto. Si estaba logueado devuelve:
  * **Si estaba logueado devuelve**:
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

  * **Si no estaba logueado devuelve**:
```
{
'loggedin': False
'producto': 'exception_in_server'
}
```

* **'Error interno ':**
    El sistema captura un evento inusual que hace que no se pueda devolver el producto.
  * **Si estaba logueado devuelve**:
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': 'exception_in_server'
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

  * **Si no estaba logueado devuelve**:
```
{
'loggedin': False
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)


* **'200 OK':**
   No ha habido ningún problema y se ha podido obtener el producto.
  * **Si estaba logueado devuelve**:
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve los productos serializados , observar serializador inferior
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

  * **Si no estaba logueado devuelve**:
```
{
'loggedin': False
'producto': Devuelve el producto serializado.
}
```
- producto: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)