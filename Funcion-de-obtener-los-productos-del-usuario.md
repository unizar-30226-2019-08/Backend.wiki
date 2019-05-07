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

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido. 

#### Movil
```
 Response(status=status.HTTP_404_NOT_FOUND)
```
#### Web
En caso web devuelve los siguientes parametros:
##### Si está logueado 
```
render(request, 'bookalo/index.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data, 'productos': []})
``` 
```
 {
'loggedin': logged,
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos del usuario. Ver ProductoSerializerList 
, 'productos': []
}
```
##### Si no esta logueado:
```
render(request, 'bookalo/index.html', {'loggedin': logged, 'productos': []})
```
```
{
'loggedin': logged, 
'productos': []
}
```


### Error 400
En caso de que el método de petición no exista el token. En el caso de movil, se lanzará este error cuando no se encuentren ni el token ni el campo uid dentro de la petición.
#### Movil
```
Response(status=status.HTTP_400_BAD_REQUEST)
```
#### Web
En web devuelve un render a 'index' con los siguientes parámetros:
```
render(request, 'bookalo/index.html', {'loggedin': False, 'productos' : []})
```
```
{
'loggedin': False, 'productos' : []
}
```

### 200 OK
En caso de que la petición se haya realizado con éxito.
#### Movil

En el caso móvil,se devolverá un diccionario JSON de producto irá separado por comas:
```
Response({'productos': serializer.data}, status=status.HTTP_200_OK)
``` 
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
#### Web
En el caso web devolverá un render a 'enventa' con los siguientes parámetros:
##### Si esta logueado:
```
render(request, 'bookalo/enventa.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data, 'productos': serializer.data})
```
```
{'loggedin': logged, 
'informacion_basica' : Devuelve una serialización del usuario. Ver UserProfileSerializer, 
'productos_favoritos': Devuelve una serialización de los productos ver ProductoSerializerList, 
'productos': Devuelve una serialización de productos. Ver ProductoSerializer}
```
- informacion_basica: [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)
##### Si no está logueado:
```
render(request, 'bookalo/enventa.html', {'loggedin': logged, 'productos': serializer.data})
```
```
{
'loggedin': logged,
'productos': Devuelve una serialización de los productos ver ProductoSerializerList
}
```

- productos: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)