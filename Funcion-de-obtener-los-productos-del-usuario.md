# Función para encontrar los productos que sean vendidos por el usuario.

### URL: /api/get_user_products
###  Método de petición: POST

|                          |    Entrada    | Salida: Error 400 - no hay token,petición incorrecta                         | Salida: Error 404  - producto no encontrado                                                                                                                            | Salida: Petición correcta - OK                                                                                                                                                                    |
|--------------------------|:-------------:|------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                          | token         |                                                                              |                                                                                                                                                                        |                                                                                                                                                                                                   |
|                          |               |                                                                              |                                                                                                                                                                        |                                                                                                                                                                                                   |
| Movil                    | HTTP_APPMOVIL | Response(status=status.HTTP_400_BAD_REQUEST)                                 | Response(status=status.HTTP_404_NOT_FOUND)                                                                                                                             | Response({'productos': serializer.data}, status=status.HTTP_200_OK)                                                                                                                               |
| Web(usuario logueado)    |               | render(request, 'bookalo/index.html', {'loggedin': False, 'productos' : []}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer , 'productos_favoritos': Productos_favoritos 'productos': []}) | render(request, 'bookalo/enventa.html', {'loggedin': logged,                          'informacion_basica' : UserProfileSerializer, 'productos_favoritos':productos_fav, 'productos': productos}) |
| Web(usuario no logueado) |               | render(request, 'bookalo/index.html', {'loggedin': False, 'productos' : []}) | render(request, 'bookalo/index.html', {'loggedin': logged, 'productos': []})                                                                                           | render(request, 'bookalo/enventa.html', {'loggedin': logged, 'productos': productos})                                                                                                             |

- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)


## Descripción
Función que devuelve la lista de productos que está vendiendo el usuario en la aplicación.

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido. En caso web devuelve los siguientes parametros:
- Si está logueado 
```
 {
'loggedin': logged,
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos del usuario. Ver ProductoSerializerList 
, 'productos': []
}
```
- Si no esta logueado:
{
'loggedin': logged, 
'productos': []
}

### Error 400
En caso de que el método de petición no exista el token. En web devuelve un render a 'index' con los siguientes parámetros:

```
{
'loggedin': False, 'productos' : []
}
```

### 200 OK
En caso de que la petición se haya realizado con éxito.
En el caso móvil,se devolverá un diccionario JSON de producto irá separado por comas:
```
{'productos': Serialización inferior}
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
En el caso web devolverá un render a 'enventa' con los siguientes parámetros:
- Si esta logueado:
```
{'loggedin': logged, 
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos ver ProductoSerializerList, 
'productos': Devuelve una serialización de productos. Ver ProductoSerializer}
```
- Si no está logueado:
```
{
'loggedin': logged,
'productos': Devuelve una serialización de los productos ver ProductoSerializerList
}
```