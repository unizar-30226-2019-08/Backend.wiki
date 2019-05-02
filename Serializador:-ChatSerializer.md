# Función de serialización de un chat
Se encarga de la transformación de un chat a formato JSON.
## Campos
```
{
'pk': Identificador único de usuario que viene determinado por el token Firebase
'vendedor': Serializador de un usuario que indica el vendedor de un producto
'comprador: Serializador de un usaurio que indica el comprador de un producto.
'producto':  Serialziador de un producto que indica el producto.
}
```
## Notas adicionales
- ['comprador'](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- ['vendedor'](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- ['producto'](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)