# Función para encontrar los productos que coincidan con la búsqueda del usuario

### URL: /api/filter_product
###  Método de petición: POST

## Descripción
Función que devuelve la lista de productos que coinciden con la búsqueda que ha realizado el usuario en la aplicación.

|       |                                              Entrada                                             | Salida: Error 400  - No hay token o información incorrecta                  | Salida: Error 400 - Petición incorrecta No logueado                                                        | Salida: Error 400 - Petición incorrecta logueado                                                                                                                    | Salida: Error 500 - error interno no logueado                                | Salida: Error 500 - error interno logueado                                                                                                                        | Salida: 200 OK                                                                                                                                                          |
|-------|:------------------------------------------------------------------------------------------------:|-----------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|       | token                                                                                            |                                                                             |                                                                                                            |                                                                                                                                                                     |                                                                              |                                                                                                                                                                   |                                                                                                                                                                         |
|       |  tags,latitud,longitud,distancia_maxima,precio_minimo,precio_maximo,calificacion_minima,busqueda |                                                                             |                                                                                                            |                                                                                                                                                                     |                                                                              |                                                                                                                                                                   |                                                                                                                                                                         |
| Movil | HTTP_APPMOVIL                                                                                    | Response(status=status.HTTP_400_BAD_REQUEST)                                | Response(status=status.HTTP_400_BAD_REQUEST)                                                               | Response(status=status.HTTP_400_BAD_REQUEST)                                                                                                                        | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)                       | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)                                                                                                            | Response({'productos': serializer.data}, status=status.HTTP_200_OK)                                                                                                     |
| Web   |                                                                                                  | render(request, 'bookalo/index.html', {'loggedin': False, 'productos': []}) |   render(request, 'bookalo/productodetallado.html', {'loggedin': False,'producto': 'exception_in_server'}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos':serializer_favs,  'productos': []}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'productos': []}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos': productos_fav, 'productos': []}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos':productos_fav, 'productos': productos}) |
|       |                                                                                                  |                                                                             |                                                                                                            |                                                                                                                                                                     |                                                                              |                                                                                                                                                                   |                                                                                                                                                                         |

- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'tags', descripción: Palabras clave introducidas por el usuario para buscar los tag de un producto.
- Clave: 'latitud', descripción: Decimal que describe la latitud a la cual se encuentra el usuario.
- Clave: 'longitud',  descripción: Decimal que describe la longitud a la cual se encuentra el usuario.
- Clave: 'precio_minimo', descripción: Entero que describe el precio mínimo para filtrar el producto.
- Clave: 'precio_maximo', descripción: Entero que describe el precio máximo para filtrar el producto.
- Clave: 'busqueda', descripción: String que designa el nombre a buscar.
- Clave: 'calificación_minima', descripción: Decimal que describe la calificación mínima asociada al usuario que vende el producto.

### Meta:
- Clave: 'HTTP_APPMOVIL', descripción: Cabecera para la identificación de dispositivos móviles.
## Valores de retorno de la petición

### Error 500
En caso de que se de un error al filtrar producto y se trate de movil en caso de móvil devolverá un render a 'index' con las siguientes características:
- Si esta logueado:
```
{
'loggedin': logged, 
'informacion_basica' : Devuelve una serialización de usuario a través de UserSerialzieProfile, '
productos_favoritos':Devuelve una serialización con los productos favoritos del usuario. Ver ProductoSerializerList, 
'productos': []
}
```
- No está logueado
```
{
'loggedin': logged, 'productos': []
}
```
### Error 400
En caso de que no se haya conseguid el token se devolverá la siguiente respuesta. En caso de web devolverá un render a 'index' con los siguientes parametros:
```
{
'loggedin': False, 
'productos': []
}
```

### 200 OK
En caso de que la petición se haya realizado con éxito.
En caso de móvil diccionario de datos JSON con la siguiente apariencia por cada producto:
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
En el caso de web devolverá una respuesta como la de continuación:
```
{'loggedin': logged, 
'informacion_basica' : Devuelve una serialización del usuario que realiza la petición. Ver UserSerialzieProfile, 
'productos_favoritos': Devuelve una serialización de productos favoritos. Ver ProductoSerializerList
'productos': Devuelve una serialización de producto. Ver parte Superior
}
```
