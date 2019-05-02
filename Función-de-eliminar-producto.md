# Función de eliminación de producto

### URL: /api/delete_product
###  Método de petición: POST

## Descripción
Método que permite la eliminación de un producto identificado con identificador **idProducto** asociado a un usuario identificado a través del uso de un token de Firebase. 

|       |    Entrada    | Salida: Error 400 - Error interno            | Salida: Error 401 - No autorizado             | Salida: Error 404  - no encontrado         | Salida: OK 201                     |   |
|-------|:-------------:|----------------------------------------------|-----------------------------------------------|--------------------------------------------|------------------------------------|---|
|       | token         |                                              |                                               |                                            |                                    |   |
|       |  idProducto   |                                              |                                               |                                            |                                    |   |
| Movil | HTTP_APPMOVIL | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_401_UNAUTHORIZED) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_200_   |   |
| Web   |               | redirect('/')                                | redirect('/')                                 | redirect('/')                              | redirect('/api/get_user_products') |   |
|       |               |                                              |                                               |                                            |                                    |   |

## Parámetros de la petición
- Clave: 'idProducto', descripción: identificador numérico asociado a un producto concreto de un usuario concreto
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el producto identificado con **idProducto** asociado al usuario identificado a través del token Firebase **token**. En caso web redirige a la página de inicio.


### Error 400
En caso de que el método de petición no sea POST , que no exista la clave '**token**' en el body de la petición o que no exista el identificador de producto '**idProducto**'. En caso de web redirige a la página de inicio.

### Error 401
En caso de que el usuario que ha intentado borrar el producto no sea el mismo que el propietario de dicho producto. En caso de web redirige a la página de inicio.

### 200 OK
En caso de que exista el usuario asociado al token Firebase **token** y a su vez, exista un producto identificado con **idProducto** asociado a dicho usuario y se haya conseguido eliminar el producto asociado al identificador. En caso web redirige a la función 'get_user_products'
