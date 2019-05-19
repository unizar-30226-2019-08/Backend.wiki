# Función de serialización de un Mensaje
Se encarga de la transformación de un mensaje a formato JSON.
## Campos
```
{
'texto': Cadena que representa el contenido del mensaje.
'hora': Hora a la que se realizó el mensaje.
'es_suyo': Booleano que indica si el usuario es el emisor del mensaje (True) o no (False).
'es_valoracion': Booleano que indica si el mensaje es sobre una valoracion (True) o no (False).
'valoracion': Serializador de una valoracion estrella si el mensaje contiene una, o null si no contiene.
}
```
- 'valoracion' :  [ValidacionEstrellaSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ValidacionEstrellaSerializer)

## Funciones útiles
- get_es_suyo : Devuelve True o False si el usuario es el emisor del mensaje.