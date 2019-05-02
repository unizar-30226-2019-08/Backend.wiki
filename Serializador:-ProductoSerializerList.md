# Función de serialización de una Lista de Productos
Se encarga de la transformación de una lista de productos a JSON.
## Campos
```
{
'pk': Identificador único de usuario que viene determinado por el token Firebase
'nombre': Cadena de caracteres que representa el nombre de un producto.
'precio': Decimal que representa el precio asociado a un producto.
'estado_producto : Cadena de caracteres que representa el estado de un producto
'estado_venta': Cadena de caracteres  que define el estado de venta del producto.
'latitud': Decimal que contiene la latitud a la que se encuentra un producto.
'longitud': Decimal que contiene la logitud en coordenadas cartesianas a la que se encuentra un producto.
'tipo_envio': Cadena de caracteres que contiene el tipo de envío de un producto
'descripcion': Cadena de caracteres que contiene la descripción de un producto.
'vendido_por': Contiene un objeto de tipo usuario serializado.
'tiene_tags': Lista de tipo *Tag* que contiene todos los tags asociados a un producto.
'num_likes': Entero que define el número de usuario que le han dado me gusta a un producto.
'contenido_multimedia': Cadena de caracteres que designa el path a un archivo multimedia.
}
```

