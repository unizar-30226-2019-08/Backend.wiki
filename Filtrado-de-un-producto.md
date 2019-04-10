# Función de filtrado de productos

### URL: /api/filter_product
###  Método de petición: POST

## Descripción
Función que permite el filtrado de productos mediante tags, distancia máxima al usuario, precio mínimo, precio máximo y valoración media del vendedor mínima.

## Parámetros de la petición
### Body: (Se presupone que en todas las situaciones, los valores serán del tipo string)
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'tags', descripción: Lista JSON con el nombre de los tags bajo los cuales desea filtrar el usuario.
- Clave: 'latitud', descripción: Valor con hasta seis dígitos de precisión decimal correspondiente a la latitud de la posición geográfica del usuario o establecida por este.
- Clave: 'longitud', descripción: Valor con hasta seis dígitos de precisión decimal correspondiente a la longitud de la posición geográfica del usuario o establecida por este.
- Clave: 'distancia_maxima', descripción: Distancia máxima en kilómetros con precisión decimal, hasta la cuál el usuario desea filtrar productos (círculo con centro en la posición geográfica del usuario y radio distancia_maxima).
- Clave: 'precio_minimo', descripción: Precio mínimo a partir del cual desea filtrar el usuario.
- Clave: 'precio_maximo', descripción: Precio máximo hasta el cual desea filtrar el usuario.
- Clave: 'calificacion_minima', descripción: Calificacion mínima a partir del cual desea filtrar el usuario.

## Valores de retorno de la petición

### Error 500
En caso de que ocurra un error en el cálculo de posición geográfica o en el seleccionado de las tags utilizadas por el usuario.

### Error 400
En caso de que la petición no tenga los campos necesarios o no sea una petición POST.

### 200 OK
En caso de que todo sea correcto y se logren filtrar adecuadamente los productos.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia por producto (si hay múltiples, será una lista separada por comas de este tipo de objeto JSON):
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