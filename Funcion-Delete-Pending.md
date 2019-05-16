# Función de reseteo del número de mensajes pendientes

### URL: /api/delete_pending
###  Método de petición: POST



## Descripción
Función que pone a 0 en el contador correspondiente, el número de mensajes que el usuario que realiza la petición tendría en el chat especificado.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario. En móvil se pasará como parámetro del body, mientras que en web se adquirirá de las cookies de sesión. |
| chat_id | ID único del chat del que se quieren obtener los mensajes |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

### Error 404
En caso de que no se encuentre el chat indicado, o que el usuario que ha realizado la petición no sea ni el vendedor ni el comprador en el chat indicado mediante el 'id_chat'

### 200 OK
En caso de que se nulifique adecuadamente el contador correspondiente al usuario del número de mensajes pendientes.