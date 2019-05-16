# Función encargada de devolver los chats asociados a un usuario.

### URL: /api/get_chats
###  Método de petición: POST, GET (web)

## Descripción
Devuelve los chats asociados a un usuario con otros usuarios y productos
## Parámetros de la petición
### Body

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| ultimo_indice | Campo opcional que indica el ultimo indice de página que ha recibido la aplicación cliente |
| elementos_pagina | El número de chats que se desean recibir por página |
| tipo_chats | Elige si quiere los chats en los que el usuario vende el producto o los chats en los que desea comprar un producto. Toma los siguientes valores: 'compra' si se desean los de compra, 'venta' si se desean los de venta, o puede dejarse vacío (o no ponerse) si se desean dos listas, una 'chat_vendedor' y otra 'chat_comprador'. |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |


## Retorno de la petición
## Resultados móvil
### 401 UNAUTHORIZED
En caso de que el usuario no tenga la sesión iniciada en la aplicación o el token de Firebase no sea válido.

### 200 OK
En caso de que los chats se hayan encontrado adecuadamente. Además, existen tres posibles retornos dependiendo del valor del campo 'tipo_chats:

En caso de que el campo estuviera vacío se retornará la siguiente información:
```
{'chat_vendedor': [
    {'pk': Identificador único del objeto chat,
    'vendedor':  {
                  'uid': Identificador único de usuario que viene determinado por el token Firebase
                  'nombre': Cadena de caracteres que define el nombre de un usuario,viene determinado tras el login social
                  'ciudad: Cadena de caracteres que representa la ciudad en la que se ubica un usuario
                  'conectado':  Designa si el usuario ha realizado alguna petición al servidor en los últimos 5 minutos.
                  'imagen_perfil': Cadena de caracteres que designa el path a una imagen
                  'media_valoraciones': Decimal que representa la media de valoraciones de un usuario
                  'numValoraciones': Número que indica la cantidad de veces que el usuario ha sido valorado
                  'ultima_conexion': Fecha de la última conexión (u hora de la última petición realizada por este usuario) del usuario
                 },
    'comprador:  {
                  'uid': Identificador único de usuario que viene determinado por el token Firebase
                  'nombre': Cadena de caracteres que define el nombre de un usuario,viene determinado tras el login social
                  'ciudad: Cadena de caracteres que representa la ciudad en la que se ubica un usuario
                  'conectado':  Designa si el usuario ha realizado alguna petición al servidor en los últimos 5 minutos.
                  'imagen_perfil': Cadena de caracteres que designa el path a una imagen
                  'media_valoraciones': Decimal que representa la media de valoraciones de un usuario
                  'numValoraciones': Número que indica la cantidad de veces que el usuario ha sido valorado
                  'ultima_conexion': Fecha de la última conexión (u hora de la última petición realizada por este usuario) del usuario
                 },
    'producto':  {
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
                 },
    'num_pendientes': Campo dependiente del usuario que ha realizado la petición. Indica el número de mensajes 
                      nuevos sin atender del usuario en ese chat. Si el usuario está mal indicado o no coincide 
                      con ninguno de los dos participantes, será 0.
                }
               ],
'chat_comprador': [lista de objetos con la misma estructura que la anterior]
}
```

En caso de que el campo contuviera 'venta':
```
{'chats':[lista con la misma estructura que las anteriormente presentadas]}
```

En caso de que el campo contuviera 'compra':
```
{'chats':[lista con la misma estructura que las anteriormente presentadas]}
```
## Resultados Web
### Render a la página chat.html si está con sesión iniciada:
Redireccionará al usuario a la página chat.html con el siguiente diccionario de datos:
```
{
    'chat_vendedor':[lista de objetos chat semejantes a las retornadas a movil],
    'chat_comprador':[lista de objetos chat semejantes a las retornadas a movil],
    'loggedin': True o False dependiendo de si el usuario está con sesión iniciada,
    'informacion_basica':informacion basica del usuario estructurada como un serializador UserSerializer (vease página de Serializadores)
    'productos_favoritos':[lista de serializadores de producto (vease página de Serializadores)]
    'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
