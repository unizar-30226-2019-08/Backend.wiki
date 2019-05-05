# Función de serialización de un producto con campos limitados
Se encarga de la transformación de un archivo multimedia a formato JSON.
## Campos
```
{
'pk:     Identificador único de usuario que viene determinado por el token Firebase
'nombre': Cadena de caracteres que representa el nombre de un producto.
'precio': Decimal que representa el precio de un producto.
'estado_venta': Cadena de caracteres que representa el estado de venta de un producto.
'contenido_multimedia': Cadena de caracteres que representa el contenido de un producto multimedia
}
```
- 'contenido_multimedia' : [MultimediaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-MultimediaSerializer)
## Funciones útiles
- get_contenido_multimedia(objeto) : Devuelve un objeto de tipo contenido multimedia identificado por objeto.pk
