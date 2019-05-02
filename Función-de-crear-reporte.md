# Función para crear un reporte a un usuario determinado

### URL: /api/create_report
###  Método de petición: POST

## Descripción
Función que crea un reporte a un usuario determinado de la aplicación.

|       |     Entrada    | Salida: Error 400 - Error interno            | Salida: Error 404                          | Salida: OK 201                           |   |
|-------|:--------------:|----------------------------------------------|--------------------------------------------|------------------------------------------|---|
|       | token          |                                              |                                            |                                          |   |
|       | uid,comentario |                                              |                                            |                                          |   |
| Movil | HTTP_APPMOVIL  | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_201_CREATED) |   |
| Web   |                | redirect('/')                                | redirect('/')                              | redirect('/api/get_user_profile')        |   |
|       |                |                                              |                                            |                                          |   |

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: uid del usuario a reportar generado por firebase y almacenado en la base de datos.
- Clave: 'comentario', descripción: Causa del reporte.

### Meta:
- Clave: 'HTTP_APPMOVIL', descripción: Cabecera para la identificación de dispositivos móviles.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario a reportar en la base de datos. En caso de web manda un redirect a la raíz '/'
 
### Error 400
En caso de que el método de petición no sea POST, o que no exista la clave 'token', 'uid' o 'comentario' en el body de la petición. En caso de web manda un redirect a la raíz '/'

### 201 CREATED
En caso de que se haya creado el reporte con éxito.
 