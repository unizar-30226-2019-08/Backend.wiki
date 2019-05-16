# Función de obtención del perfil de usuario

### URL: /api/send_message
###  Método de petición: POST,GET

## Descripción
Función que se encarga de generar una instancia en la base de datos de un mensaje dato por un usuario determinado para un chat concreto



## Parámetros de la petición
### Body:

| Clave   | Descripción                                                                                         |
|---------|-----------------------------------------------------------------------------------------------------|
| token   | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| id_chat | Identificador único de chat entre dos usuarios                                                      |
| mensaje | Cadena de caracteres relativa al mensaje que el usuario desea mandar a la aplicación.               |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición

### Error 401 UNAUTHORIZED
El usuario no se encuentra logueado o no se ha mandado correctamente el token.

### Error 404 NOT FOUND
Si ha habido algún error creando el mensaje para el chat.

### Error 500 INTERNAL SERVER ERROR
Si ha ocurrido algún error en el envío del mensaje mediante FCM.

### Salida 200 OK
Se ha creado correctamente el mensaje. Como resultado, se enviará un mensaje mediante FCM con la siguiente estructuración:
```
{"registration_ids":[token],
        "notification":{
            "title":Nombre del usuario - Nombre del producto,
            "body": Contenido de texto del mensaje
        },
        "data":{
            "chat":{
                       "pk":1,
                       "vendedor":{
                           "conectado":si el usuario ha realizado alguna peticion al sistema en los ultimos 5 minutos,
                           "numValoraciones":número de valoraciones totales que ha recibido el usuario,
                           "uid":UID del usuario,
                           "nombre":Nombre del usuario que vende el producto,
                           "ciudad":Ciudad en la que se encuentra el usuario que vende el producto,
                           "imagen_perfil":Enlace a la imagen de perfil del usuario que vende el producto,
                           "media_valoraciones":Media de todas las valoraciones que ha recibido el usuario,
                           "ultima_conexion":Timestamp que indica la última fecha de conexión del usuario
                      },
                      "vendedor":{
                           "conectado":si el usuario ha realizado alguna peticion al sistema en los ultimos 5 minutos,
                           "numValoraciones":número de valoraciones totales que ha recibido el usuario,
                           "uid":UID del usuario,
                           "nombre":Nombre del usuario que vende el producto,
                           "ciudad":Ciudad en la que se encuentra el usuario que vende el producto,
                           "imagen_perfil":Enlace a la imagen de perfil del usuario que vende el producto,
                           "media_valoraciones":Media de todas las valoraciones que ha recibido el usuario,
                           "ultima_conexion":Timestamp que indica la última fecha de conexión del usuario
                      },
                      "producto":{
                           'pk': Identificador único de usuario que viene determinado por el token Firebase
                           'nombre': Cadena de caracteres que representa el nombre de un producto.
                           'precio': Decimal que representa el precio asociado a un producto.
                           'estado_producto : Cadena de caracteres que representa el estado de un producto.
                           'estado_venta': Cadena de caracteres que define el estado de venta del producto.
                           'valoracion_media_usuario' : Entero con la valoración media del usuario que ha creado el producto.
                           'latitud': Decimal que contiene la latitud a la que se encuentra un producto.
                           'longitud': Decimal que contiene la logitud en coordenadas cartesianas a la que se encuentra un producto.
                           'tipo_envio': Cadena de caracteres que contiene el tipo de envío de un producto
                           'descripcion': Cadena de caracteres que contiene la descripción de un producto.
                           'tiene_tags': Lista de tipo tag que contiene todos los tags asociados a un producto.
                           'num_likes': Entero que define el número de usuario que le han dado me gusta a un producto.
                           'contenido_multimedia': Cadena de caracteres que designa el path a un archivo multimedia.
                           'isbn': Cadena representando el ISBN del producto, si este es un libro.
                      }
            },
            "soy_vendedor": Indica si el usuario que ha enviado el mensaje es el vendedor o no (true o false),
            "mensaje":{
                "texto": Texto del mensaje enviado,
                "timestamp": Timestamp en el que se envió el mensaje,
                "es_mio": Booleano que indica si el mensaje es del propio usuario pero enviado desde otra de sus máquinas
            }
        }
}
```