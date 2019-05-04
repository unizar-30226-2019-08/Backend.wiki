# Función para guardar en favoritos y dar un like a un producto por parte de un usuario.

### URL: /api/get_pending_notifications
###  Método de petición: POST

## Descripción
Función que se encarga de devolver las notificaciones pendientes asociadas a un usuario.

## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string):

| Clave | Descripción                                                                      |
|-------|----------------------------------------------------------------------------------|
| token | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario asociado al token Firebase **token** devolverá una respuesta de Error 404.

```
Response(status=status.HTTP_404_NOT_FOUND)
```

### Error 500
En caso de salte alguna excepción en la ejecucción de la funcion, devolverá una respuesta HTML con código 500.
```
Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```

### 200 OK
En caso de que el token de usuario sea correcto devolverá una respuesta con los siguientes parámetros:
```
{
'notificaciones': Contiene un serializador de tipo NotificationSerializer
}
```

- 'notificaciones': [NotificacionesSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Notificaciones-serializer)