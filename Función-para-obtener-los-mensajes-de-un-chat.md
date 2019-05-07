# Función para encontrar todos los mensajes de un chat especificado.

### URL: /api/get_messages
###  Método de petición: POST



## Descripción
Función que devuelve la lista de valoraciones que han sido realizadas hacia un usuario concreto,


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| chat_id | ID único del chat del que se quieren obtener los mensajes |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

### Error 400
En caso de que o bien el token o bien el identificador del chat no se hayan pasado como parámetros.

### Error 404
En caso de que no se encuentren los mensajes del chat especificado, ya sea porque el chat no existe o porque el usuario no existe.

### 200 OK
En caso de que se encuentren los mensajes correspondientes al chat del que se están pidiendo. Además se devolverá un diccionario JSON con el siguiente aspecto:

```
{
    'mensajes': [
        {
            'texto': Contenido del mensaje.
            'hora': Fecha/hora en la que fue enviada el mensaje
            'es_suyo': Booleano que indica si el mensaje lo envió el usuario que está accediendo al chat o no
        },]
}
```