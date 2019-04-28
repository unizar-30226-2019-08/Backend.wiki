# Función para mostrar la vista inicial de la aplicacion con los productos

### URL: /api/generic_product_view
###  Método de petición: GET

## Descripción
Función que devuelve la lista de productos ordenados según los likes que tengan, para la vista inicial de la aplicación.

## Valores de retorno de la petición
### Error 404 
En caso de no encontrar el producto no se haya encontrado y sea de móvil. En caso de web, devuelve un render a productodetallado con los siguientes datos:
- Si el usuario está logueado.
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- Si no está logueado.
```
{
'loggedin': False
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```

### Error 500
En caso de que se de un error al recuperarse los productos de la base de datos. En caso de web, devuelve un render a productodetallado con los siguientes datos:
- Si el usuario está logueado.
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Exception_in_server
}
```
- Si no está logueado.
```
{
'loggedin': False
'producto':Exception_in_server
}
```

### Error 400
En caso de que el método de petición no sea de tipo GET.

### 200 OK
En caso de que la petición se haya realizado con éxito.
En caso de móvil,se devolverá un diccionario de datos JSON con la siguiente apariencia por cada producto:
- Petición móvil
```
{'producto': Devuelve un producto serializado}
```
- Producto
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
En caso de web, devuelve un render a productodetallado con los siguientes datos:
- Si el usuario está logueado.
```
{
'loggedin': True
'informacion_basica' : Devuelve el usuario serializado. El JSON Se puede observar en el módulo serializers, UserProfilSerializer
'productos_favoritos': Devuelve los productos favoritos serializados del usuario serializados. El JSON se puede observar en el móduglo serializers, ProductoSerializerList
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
- Si no está logueado.
```
{
'loggedin': False
'producto': Devuelve el producto serializado. Mirar el caso 200 OK
}
```
