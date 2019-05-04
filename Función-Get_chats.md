# Función encargada de devolver los chats asociados a un usuario.

### URL: /api/get_chats
###  Método de petición: POST,GET

## Descripción
Devuelve los chats asociados a un usuario con otros usuarios y productos
## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |


## Retorno de la petición

### El usuario está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
'informacion_basica' : Usuario serializado. Ver UserProfileSerializer
}
```
- 'informacion_basica': [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
### El usuario no está está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
}
```