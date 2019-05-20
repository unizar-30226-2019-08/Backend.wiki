# Función de serialización de un chat
Se encarga de la transformación de un chat a formato JSON.
## Campos
```
{
'pk': Identificador único de usuario que viene determinado por el token Firebase
'vendedor': Serializador de un usuario que indica el vendedor de un producto
'comprador: Serializador de un usaurio que indica el comprador de un producto.
'producto':  Serializador de un producto que indica el producto.
'num_pendientes': Entero que representa el número de mensajes pendientes de ese chat con respecto al usuario.
'ultimo_mensaje': Serializador del último mensaje enviado en un chat. Si no hay mensajes en este chat, este campo no se incluye.
}
```
## Notas adicionales
- 'comprador': [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'vendedor': [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'producto': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'ultimo_mensaje': [MensajeSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-MensajeSerializer)