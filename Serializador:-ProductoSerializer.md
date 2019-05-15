# Función de serialización de la información de un Producto
Se encarga de la transformación de la información interna de un producto a formato JSON.
## Campos
```
{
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
'tiene_tags': Serializador de tag, TagSerializer, que contiene todos los tags asociados a un producto.
'num_likes': Entero que define el número de usuario que le han dado me gusta a un producto.
'contenido_multimedia': Serializador del contenido multimedia del producto, MultimediaSerializer.
'isbn': Cadena representando el ISBN del producto, si este es un libro.
}
```
- 'contenido_multimedia' : [MultimediaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-MultimediaSerializer)
- 'tiene_tags' : [TagSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-TagSerializer)


## Funciones útiles
- get_contenido_multimedia : Devuelve contenido multimedia asociado a un usuario.
- get_valoracion_media_usuario: Devuelve la valoración media del usuario que ha vendido el producto.
- get_precio: Devuelve el precio del producto en forma de Decimal.
- get_latitud: Devuelve la latitud del producto en forma de Decimal.
- get_longitud: Devuelve la longitud del producto en forma de Decimal.
