# Función para mostrar la vista general con productos de la aplicación

### URL: /api/generic_product_view
###  Método de petición: POST

## Descripción
Función que permite el inicio de sesión y el registro de usuarios haciendo uso del login social que provee Google a través de Firebase.

## Parámetros de la petición

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido.

### Error 400
En caso de que el método de petición no sea POST.

### 200 OK
En caso de que la petición se haya realizado con éxito.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "nombre":"", 
    "precio":"",
    "estado_producto":"",
    "estado_venta":"",
    "latitud":"",
    "longitud":"",
    "tipo_envio":"",
    "descripcion":"", 
    "vendido_por":"",
            "uid":"uid_del_usuario_generado_por_firebase",
            "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
            "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
            "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos,
    "tiene_tags":"",
            "nombre":"",
            "es_predeterminado":"",
    "num_likes":"",
    "contenido_multimedia":"",
            "contenido_url":"", 
            "orden_en_producto":""
}
```