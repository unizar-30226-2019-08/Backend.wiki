# Función para encontrar los productos que coincidan con la búsqueda del usuario

### URL: /api/filter_product
###  Método de petición: POST

## Descripción
Función que devuelve la lista de productos que coinciden con la búsqueda que ha realizado el usuario en la aplicación.

## Parámetros de la petición
### Body:
| Clave               | Descripción                                                                                         |   |
|---------------------|-----------------------------------------------------------------------------------------------------|---|
| token               | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |   |
| tags                | Palabras clave introducidas por el usuario para buscar los tag de un producto.                      |   |
| latitud             | Decimal que describe la latitud a la cual se encuentra el usuario                                   |   |
| logitud             | Decimal que describe la longitud a la cual se encuentra el usuario.                                 |   |
| precio_minimo       | Entero que describe el precio mínimo para filtrar el producto.                                      |   |
| precio_maximo       | Entero que describe el precio máximo para filtrar el producto.                                      |   |
| busqueda            | String que designa el nombre a buscar.                                                              |   |
| calificacion_minima | Decimal que describe la calificación mínima asociada al usuario que vende el producto.              |   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |


### Error 500
#### Movil
En caso de que se de un error al filtrar producto y se trate de movil en caso de móvil devolverá un render a 'index' con las siguientes características:
```
Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR) 
```

#### Web
##### Si esta logueado:
```
render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data, 'productos': []})
```
```
{
'loggedin': logged, 
'informacion_basica' : Devuelve una serialización de usuario a través de UserSerialzieProfile, '
productos_favoritos':Devuelve una serialización con los productos favoritos del usuario. Ver ProductoSerializerList, 
'productos': []
}
```
##### No está logueado
``` 
render(request, 'bookalo/index.html', {'loggedin': logged, 'productos': []})
``` 
```
{
'loggedin': logged, 'productos': []
}
```
### Error 400
#### Movil

En caso de que no se haya conseguid el token se devolverá la siguiente respuesta. 
```
Response(status=status.HTTP_400_BAD_REQUEST)
```
#### Web
En caso de web devolverá un render a 'index' con los siguientes parametros:

```
 render(request, 'bookalo/index.html', {'loggedin': False, 'productos': []})
```

```
{
'loggedin': False, 
'productos': []
}
```

### 200 OK
#### Movil
En caso de que la petición se haya realizado con éxito.
En caso de móvil diccionario de datos JSON con la siguiente apariencia por cada producto:
```
Response({'productos': serializer.data}, status=status.HTTP_200_OK)
```
```
{'productos': Serialización de producto inferior.
}
```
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
    "vendido_por":"Usuario que ha puesto a la venta el producto"
    {
            "uid":"uid_del_usuario_generado_por_firebase",
            "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
            "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
            "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos
    },
    "tiene_tags":"Los tags que tiene el producto"
    [{
            "nombre":"Nombre del tag",
            "es_predeterminado":"True o False //Marca si un tag ha sido creado por los administradores de la aplicación"
    }],
    "num_likes":"Likes acumulados por el producto",
    "contenido_multimedia":"Los contenidos multimedia que tiene el producto"
    {
            "contenido_url":"contenido multmedia", 
            "orden_en_producto":"Orden del contenido multimedia dentro del producto"
    }
}
```
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

#### Web

En el caso de web devolverá una respuesta como la de continuación:
```
render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data, 'productos': serializer.data})
```
```
{'loggedin': logged, 
'informacion_basica' : Devuelve una serialización del usuario que realiza la petición. Ver UserSerialzieProfile, 
'productos_favoritos': Devuelve una serialización de productos favoritos. Ver ProductoSerializerList
'productos': Devuelve una serialización de producto. Ver parte Superior
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_avoritos':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'productos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
