# Función de obtención del perfil de usuario

### URL: /api/get_user_profile
###  Método de petición: POST

## Descripción
Función que devuelve todo el perfil de un usuario, incluyendo sus productos y sus valoraciones.

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: Uid almacenado en la base de datos del usuario del que se quiere ver el perfil.

## Hace uso de:
- Módulo funciones_usuario : usuario_login,check_userlogged_in,usuario_getvaloraciones
- Módulo productos: ProductosFavoritos
- Módulo serializers : UserSerializer,ProductoSerializerList, ProductosFavoritos

## Valores  de la petición

### Token vacío
Devuelve una respuesta a la página anterior con los siguientes parámetros:
```
{
'loggedin': False,
'error' : 'El usuario no se ha encontrado.'
}
```

### El usuario no está loguado.
Devuelve un render a la página index con los siguientes parámetros.
```
{
'loggedin': False,
'error' : 'No ha iniciado sesión'
}
```
### A fallado algo durante la ejecución 
Devuelve un render a la página perfilUsuario con los siguientes parámetros:
```
{
'loggedin': True, 
'informacion_basica' : [],
'productos' : [],
'valoraciones': []
}
```

### 200 OK
En caso de que se hayan recuperado los datos del perfil del usuario.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "uid":"uid_del_usuario_generado_por_firebase",
    "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
    "esta_baneado":"True o False, indica si un usuario ha llegado al limite de reportes y se le prohibe el acceso a la aplicacion", 
    "usuario_valorado_estrella":"La valoración del usuario realizada por otro usuario tras una venta",
          "estrellas:"Numero de estrellas que ha recibido", 
          "comentario":"Comentario de la valoración", 
          "timestamp":"Fecha y hora de la realización de la valoración", 
          "usuario_que_valora":"Usuario que ha valorado al otro usuario",
          { 
                "uid":"uid_del_usuario_generado_por_firebase",
                "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
                "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
                "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos
          }
          'producto_asociado',
          {
                "nombre:"Nombre del producto", 
                "precio":"Precio del producto", 
                "estado_venta":"Estado en el que se encuentra la venta: En venta, Reservado, Vendido", 
                "contenido_multimedia":"Los contenidos multimedia que tiene el producto"
                [{
                      "contenido_url":"contenido multmedia", 
                     "orden_en_producto":"Orden del contenido multimedia dentro del producto"
                }],
          },
    "producto_del_usuario":
    [{
          "nombre":"Nombre del producto", 
          "precio":"Precio del producto",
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
          "tiene_tags":
          [{
                "nombre":"Nombre del tag",
                "es_predeterminado":"True o False //Marca si un tag ha sido creado por los administradores de la aplicación"
          }],
         "num_likes":"Likes acumulados por el producto",
         "contenido_multimedia":
         [{
               "contenido_url":"contenido multmedia", 
               "orden_en_producto":"Orden del contenido multimedia dentro del producto"
         }]
    }]
}
```