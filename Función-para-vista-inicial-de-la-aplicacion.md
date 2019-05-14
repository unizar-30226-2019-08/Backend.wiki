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
### Error 404 
#### Movil
En caso de no encontrar el producto no se haya encontrado y sea de móvil. 
```
Response(status=status.HTTP_404_NOT_FOUND)
``` 
#### Web
En caso de web, devuelve un render a productodetallado con los siguientes datos:
##### Si el usuario está logueado.
```
render(request, 'bookalo/productodetallado.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(user).data, 'productos_favoritos':serializer_favs.data,  'producto': serializer.data})
``` 

```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)


##### Si no está logueado.

```
render(request, 'bookalo/productodetallado.html', {'loggedin': False,'producto': serializer.data})
``` 

```
{
'loggedin': False
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

### Error 500
En caso de que se de un error al recuperarse los productos de la base de datos. En caso de web, devuelve un render a productodetallado con los siguientes datos:
#### Movil
```
Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```
#### Web
##### Si el usuario está logueado.
```
render(request, 'bookalo/productodetallado.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(user).data, 'productos_favoritos':serializer_favs.data,  'producto': 'exception_in_server'})
```
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Exception_in_server
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

##### Si no está logueado.
```
render(request, 'bookalo/productodetallado.html', {'loggedin': False,'producto': 'exception_in_server'})
```
```
{
'loggedin': False
'producto':Exception_in_server
}
```


### 200 OK
En caso de que la petición se haya realizado con éxito.
En caso de móvil,se devolverá un diccionario de datos JSON con la siguiente apariencia por cada producto:
#### Movil
```
Response({'producto': serializer.data}, status=status.HTTP_200_OK)
```
```
{'producto': Devuelve un producto serializado}
```
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

```
{
    "nombre":"nombre del producto", 
    "precio":"precio del producto",
    "estado_producto":"Estado en el que se encuentra el producto: Nuevo, Semi-nuevo, Usado, Antigüedad, Roto, Desgastado",
    "estado_venta":"Estado en el que se encuentra la venta: En venta, Reservado, Vendido",
    "latitud":"Latitud del producto",
    "longitud":"Longitud del producto",
    "tipo_envio":"Si el usuario que ha colgado el producto esta dispuestos a enviar a domicilio o no",
    "descripcion":"Descripcion asociada al producto", 
    "vendido_por":"Usuario que ha puesto a la venta el producto",
            "uid":"uid_del_usuario_generado_por_firebase",
            "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
            "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
            "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos,
    "tiene_tags":"Los tags que tiene el producto",
            "nombre":"Nombre del tag",
            "es_predeterminado":"True o False //Marca si un tag ha sido creado por los administradores de la aplicación",
    "num_likes":"Likes acumulados por el producto",
    "contenido_multimedia":"Los contenidos multimedia que tiene el producto",
            "contenido_url":"contenido multmedia", 
            "orden_en_producto":"Orden del contenido multimedia dentro del producto"
}
```
#### Web

En caso de web, devuelve un render a productodetallado con los siguientes datos:

##### Si el usuario está logueado.
```
render(request, 'bookalo/productodetallado.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(user).data, 'productos_favoritos':serializer_favs.data,  'producto': serializer.data}) 
```
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)
##### Si no está logueado.
```
render(request, 'bookalo/productodetallado.html', {'loggedin': False, 'producto': serializer.data})
```
```
{
'loggedin': False
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}

- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

