# Función de obtención del perfil de usuario

### URL: /api/send_message
###  Método de petición: POST,GET

## Descripción
Función que se encarga de generar una instancia en la base de datos de un mensaje dato por un usuario determinado para un chat concreto



## Parámetros de la petición
### Body:

| Clave   | Descripción                                                                                         |
|---------|-----------------------------------------------------------------------------------------------------|
| token   | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| id_chat | Identificador único de chat entre dos usuarios                                                      |
| mensaje | Cadena de caracteres relativa al mensaje que el usuario desea mandar a la aplicación.               |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición

### Error 401
El usuario no se encuentra logueado o no se ha mandado correctamente el token

```
Response(status=status.HTTP_401_UNAUTHORIZED)
```

### Error 404
Si ha habido algún error creando el mensaje para el chat
```
Response(status=status.HTTP_404_NOT_FOUND)
```

### Salida 200 OK
Se ha creado correctamente el mensaje
```
Response(status=status.HTTP_200_OK)	
```