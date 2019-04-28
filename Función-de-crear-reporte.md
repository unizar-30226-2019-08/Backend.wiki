# Función para crear un reporte a un usuario determinado

### URL: /api/create_report
###  Método de petición: POST

## Descripción
Función que crea un reporte a un usuario determinado de la aplicación.

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: uid del usuario a reportar generado por firebase y almacenado en la base de datos.
- Clave: 'comentario', descripción: Causa del reporte.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario a reportar en la base de datos. En caso de web manda un redirect a la raíz '/'
 
### Error 400
En caso de que el método de petición no sea POST, o que no exista la clave 'token', 'uid' o 'comentario' en el body de la petición. En caso de web manda un redirect a la raíz '/'

### 201 CREATED
En caso de que se haya creado el reporte con éxito. En caso de web manda un redirect a la raíz '/'
 