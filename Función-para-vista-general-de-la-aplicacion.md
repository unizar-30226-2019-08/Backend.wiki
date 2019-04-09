# Función para mostrar la vista general con productos de la aplicación

### URL: /api/generic_product_view
###  Método de petición: POST

## Descripción
Función que permite el inicio de sesión y el registro de usuarios haciendo uso del login social que provee Google a través de Firebase.

## Parámetros de la petición
### Body:
Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido.

### Error 401
En caso de que el usuario este tenga prohibido el uso de su cuenta debido a un baneo por acumulación de reportes.

### Error 400
En caso de que el método de petición no sea POST o que no exista la clave 'token' en el body de la petición.

### 200 OK
En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "uid":"uid_del_usuario_generado_por_firebase",
    "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
    "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
    "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos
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
}
```