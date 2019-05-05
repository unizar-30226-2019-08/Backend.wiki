# Función encargada de devolver los chats asociados a un usuario.

### URL: /api/get_chats
###  Método de petición: POST,GET

## Descripción
Devuelve los chats asociados a un usuario con otros usuarios y productos
## Parámetros de la petición
### Body

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |


## Retorno de la petición

### El usuario está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
'informacion_basica' : Usuario serializado. Ver UserProfileSerializer
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
### El usuario no está está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
}
```