# Función de obtención del perfil de usuario

### URL: /api/rate_user
###  Método de petición: POST,GET

## Descripción
Función encargada del rating de un producto una vez la venta esté cerrada. En caso móvil las estrellas son multiplicadas por 2.

## Parámetros de la petición
### Body:

| Clave                | Descripción                                                                                         |
|----------------------|-----------------------------------------------------------------------------------------------------|
| token                | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| estrellas            | Entero que define la valoración en estrellas que se desea dar                                       |
| uid_usuario_valorado | Identificador único de usuario                                                                      |
| comentario           | Cadena de caracteres que añade una descripción a la valoración                                      |
| id_producto_valorado | Identificador único de producto                                                                     |


### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición

### Usuario no logueado o no hay token
Devuelve una respuesta a la página anterior con los siguientes parámetros:
#### Movil
### Error 401
El usuario no esta logeado o no esta autorizado
```
Response(status=status.HTTP_401_UNAUTHORIZED)
```
### Error 404
No se ha podido encontrar el usuario o no se ha podido crear la 'valoracion_estrella' correctamente.
```
Response(status=status.HTTP_404_NOT_FOUND)	
```
### Salida 200, OK
Se ha podido crear el producto satisfactoriamente
```
Response(status=status.HTTP_200_OK)
```

#### Web
Devuelve una redirección a chat.html con los siguientes parámetros:
```
render(request, 'bookalo/chat.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 
			'productos_favoritos': serializer_favs.data,'tiene_notificaciones':tiene_notificaciones})
```
```
{
'loggedin': logged,
'informacion_basica' : UserProfileSerializer(user).data , 
'productos_favoritos': Serialización de productos, 
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos':[ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

