# Función encargada de devolver los chats asociados a un usuario.

### URL: /api/get_chats
###  Método de petición: POST,GET

## Descripción
Devuelve los chats asociados a un usuario con otros usuarios y productos
## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.

|       |    Entrada    | Salida: Usuario logueado                                                                                 | Salida: Usuario no logueado                                |   |
|-------|:-------------:|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------|---|
|       | token         |                                                                                                          |                                                            |   |
|       |  idProducto   |                                                                                                          |                                                            |   |
| Movil | HTTP_APPMOVIL | render(request, 'bookalo/chat.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer}) | render(request, 'bookalo/chat.html', {'loggedin': logged}) |   |
| Web   |               | render(request, 'bookalo/chat.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer}) | render(request, 'bookalo/chat.html', {'loggedin': logged}) |   |
|       |               |                                                                                                          |                                                            |   |


## Retorno de la petición

### El usuario está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
'informacion_basica' : Usuario serializado. Ver UserProfileSerializer
}
```
### El usuario no está está logeado.
Devuelve un render a 'chat.html' con los siguientes parámetros:
```
{'loggedin': logged, 
}
```