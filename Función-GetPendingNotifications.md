# Función para guardar en favoritos y dar un like a un producto por parte de un usuario.

### URL: /api/get_pending_notifications
###  Método de petición: POST

## Descripción
Función que se encarga de devolver las notificaciones pendientes asociadas a un usuario.

|       |    Entrada    | Salida: Error 400                            | Salida: Error 404                          | Salida: Error 500                                      |  Salida: Ok 200                                                |
|-------|:-------------:|----------------------------------------------|--------------------------------------------|--------------------------------------------------------|----------------------------------------------------------------|
|       | token         |                                              |                                            |                                                        |                                                                |
| Movil | HTTP_APPMOVIL | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR) | Response({'notifiaciones': result}, status=status.HTTP_200_OK) |
| Web   |               | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR) | Response({'notifiaciones': result}, status=status.HTTP_200_OK) |
|       |               |                                              |                                            |                                                        |                                                                |

## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string):

- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.


## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario asociado al token Firebase **token** devolverá una respuesta de Error 404.

### Error 500
En caso de salte alguna excepción en la ejecucción de la funcion, devolverá una respuesta HTML con código 500.

### 200 OK
En caso de que el token de usuario sea correcto devolverá una respuesta con los siguientes parámetros:
```
{
'notificaciones': Contiene un serializador de tipo NotificationSerializer
}
```

