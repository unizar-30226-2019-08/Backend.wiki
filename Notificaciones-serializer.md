# Función de serialización de un producto con campos limitados
Se encarga de la transformación de una notificacion a formato JSON.
## Campos
```
{
'usuario_pendiente:     Identificador único de usuario que viene determinado por el token Firebase
'descripcion_notificacion': Cadena de caracteres relativa a la descripcion de la notificacion
}
```
- 'usuario_pendiente': [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)