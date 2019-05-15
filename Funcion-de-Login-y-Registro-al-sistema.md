# Función de Login y creación de usuarios mediante login social

### URL: /api/login
###  Método de petición: POST,GET

## Descripción
Función que permite el inicio de sesión y el registro de usuarios haciendo uso del login social que provee Google a través de Firebase.

## Parámetros de la petición
### Body

| Clave     | Descripción                                                                      |
|-----------|----------------------------------------------------------------------------------|
| token     | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| latitud   | Decimal que indica la latitud a la cual se encuentra el usuario                  |
| longitud  | Decimal que indica la longitud a la cual se encuentra el usuario                 |
| fcm_token | Token Firebase Cloud Messaging para el posterior uso del chat                    |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición
- retorno : [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)


###  Resultados Movil

### Error 400
En caso de que el método de petición no sea POST y que se trate de una petición de móvil.

#### Error 401
En caso de que el usuario este tenga prohibido el uso de su cuenta debido a un bloqueo por acumulación de reportes.

#### Error 404
En caso de que no se haya encontrado al usuario , devuelve un response indicando error 404.


### 200 OK
En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.Devuelve una serialización de usuario.

```
{
'uid':  Identificador único de usuario que viene determinado por el token Firebase.
'nombre': Cadena de caracteres que designa el nombre de un usuario.
'imagen_perfil': Cadena de caracteres que designa el path a un archivo multimedia.
'media_valoraciones': Decimal que represeta la valoración media de un usaurio.
'esta_baneado': Verdad si y solo sí el usuario se encuentra baneado.
'producto_del_usuario': Continene una serialización de los productos de un usuario.
'productos_favoritos': Contiene una seialización de productos con los productos favoritos de un usuario.
}
```

###  Resultados Web
- **Usuario baneado**: El usuario está baneado del sistema y no se le permite el acceso. Devuelve una petición a la petición anterior con los siguientes parametros.
```
{'error' : 'El usuario esta baneado.'}
```
- **Usuario no encontrado**: El usuario no ha sido encontrado en el sistema.Devuelve una petición a la página anterior con los siguientes parametros.
```
{'error' : 'El usuario no existe.'}
```
- **Token no recibido**: Se ha enviado incorrectamente el token y no se puede iniciar sesión.
```
{'error' : 'Token no recibido.'}
```
- ** 200 OK ** : Devuelve una petición a la página anterior con los siguientes parámetros.Devuelve una serialización de usuario.

```
{
'uid':  Identificador único de usuario que viene determinado por el token Firebase.
'nombre': Cadena de caracteres que designa el nombre de un usuario.
'imagen_perfil': Cadena de caracteres que designa el path a un archivo multimedia.
'media_valoraciones': Decimal que represeta la valoración media de un usaurio.
'esta_baneado': Verdad si y solo sí el usuario se encuentra baneado.
'producto_del_usuario': Continene una serialización de los productos de un usuario.
'productos_favoritos': Contiene una seialización de productos con los productos favoritos de un usuario.
}
```
