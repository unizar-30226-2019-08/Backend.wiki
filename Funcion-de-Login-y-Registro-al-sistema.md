# Función de Login y creación de usuarios mediante login social

### URL: /api/login
###  Método de petición: POST,GET

## Descripción
Función que permite el inicio de sesión y el registro de usuarios haciendo uso del login social que provee Google a través de Firebase.

## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición
- retorno : [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)

### Error 401
En caso de que el usuario este tenga prohibido el uso de su cuenta debido a un bloqueo por acumulación de reportes.

### Error 404
En caso de que no se haya encontrado al usuario , devuelve un response indicando error 404.

### Error 400
En caso de que el método de petición no sea POST y que se trate de una petición de móvil, en caso de web devolverá como respuesta la página anterior.

### Error durante la verificación.
En caso de cualquier error durante la verificación se devolverá en el caso de movil una redirección a la página anterior con el siguiente parámetro:
```
{'error' : 'Token no recibido'}
```
En el caso de web, se devolverá una petición de error descrita anteriormente

### 200 OK
En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "uid":"uid_del_usuario_generado_por_firebase",
    "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
    "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
    "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos
    "imagen_perfil": Contiene el path a la imagen de perfil del usuario
    "media_valoraciones": Decimal que describe la media de valoraciones de ese usuario
}
```
### 201 CREATED
En caso de que el usuario no existiera en la base de datos del servidor y haya sido registrado durante la ejecución de la petición.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "uid":"uid_del_usuario_generado_por_firebase",
    "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
    "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
    "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos
    "imagen_perfil": Contiene el path a la imagen de perfil del usuario
    "media_valoraciones": Decimal que describe la media de valoraciones de ese usuario
}
```