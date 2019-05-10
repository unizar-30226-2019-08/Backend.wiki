# Función de serialización de un Mensaje
Se encarga de la transformación de un mensaje a formato JSON.
## Campos
```
{
'texto': Cadena que representa el contenido del mensaje.
'hora': Hora a la que se realizó el mensaje.
'es_suyo': Booleano que indica si el usuario es el emisor del mensaje (True) o no (False).
}
```

## Funciones útiles
- get_es_suyo : Devuelve True o False si el usuario es el emisor del mensaje.