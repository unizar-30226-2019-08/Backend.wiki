# Función de serialización de un usuario
Se encarga de la transformación de un usuario a formato JSON.
## Campos
```
{
'pk': Contiene un identificador único de reporte
'usuario_reportado': Contiene una serialización de un usuario.
'causa': Cadena de caracteres que designa la causa asociada a un reporte.
'comentario': Cadena de caracteres que representa un comentario acerca del reporte.
}
```
- 'usuario_reportado': [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)