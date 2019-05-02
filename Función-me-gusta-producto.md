# Función para guardar en favoritos y dar un like a un producto por parte de un usuario.

### URL: /api/like_product
###  Método de petición: POST

## Descripción
Función que permite que el usuario de me gusta a un producto concreto y este se guarde en su lista de favoritos, para que pueda acceder fácilmente a este desde su perfil.

|       |    Entrada    | Salida: Error 400 - Error interno            | Salida: Error 404  - no encontrado         | Salida: OK 201                    |   |
|-------|:-------------:|----------------------------------------------|--------------------------------------------|-----------------------------------|---|
|       | token         |                                              |                                            |                                   |   |
|       |  idProducto   |                                              |                                            |                                   |   |
| Movil | HTTP_APPMOVIL | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_200_  |   |
| Web   |               | redirect('/')                                | redirect('/')                              | redirect('/api/get_user_profile') |   |
|       |               |                                              |                                            |                                   |   |

## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'idProducto', descripción: Id numérico (clave asociada en la base de datos del sistema) del producto.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el producto indicado por la petición o que el usuario que está realizando la petición no tenga una sesión iniciada en el sistema o no exista. En caso de web redirige a la página de inicio.

### Error 400
En caso de que el método de petición no sea POST o que no exista alguno de los parámetros necesarios en el body de la petición. En caso de web redirige a la página de inicio.

### 200 OK
En caso de que tanto el producto como el usuario sean correctos y se haya procesado la petición correctamente. En caso de web redirige a la página de inicio.