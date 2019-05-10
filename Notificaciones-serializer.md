# Función de serialización de un producto con campos limitados
Se encarga de la transformación de una notificacion a formato JSON.
## Campos
```
{
'producto': Contiene una serializacion del producto sobre el que se ha realizado la notificacion.
'descripcion_notificacion': Cadena de caracteres relativa a la descripcion de la notificacion.
}
```
- 'producto': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)