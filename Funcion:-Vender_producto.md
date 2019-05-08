# Función encargada de gestionar la venta de un producto y de notificarlo posteriormente a los usuarios.

### URL: api/marcar_vendido
###  Método de petición: POST,GET

## Descripción
Función que se encarga del visualizado de la creación de un producto nuevo


## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:

| Clave   | Descripción                                                                                       |
|---------|---------------------------------------------------------------------------------------------------|
| token   | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.                  |
| id_chat | Identificador único de chat , que marca la conversación entre dos usuarios y el producto objetivo |




### Error 400 
En caso de que no exista el token o identificador de usuario o se hayan envíado incorrectamente
``` 
Response(status=status.HTTP_400_BAD_REQUEST))
```

### Error 404
No se ha encontrado el chat objetivo o no se puede acceder a él o a alguno de los campos subyacentes a él.
```
Response(status=status.HTTP_404_NOT_FOUND)
```

### Error 500
Ha habido algún problema interno a la hora de marcar el producto como vendido o la hora de guardar las notificaciones en el sistema
```
Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```

### Salida 200, OK
Se han creado correctamente las dos instancias de notificaciones en la base de datos para avisar posteriormente a estos usuarios.
```
Response(status=status.HTTP_200_OK)
```


