# Función de creación de un nuevo producto

### URL: /api/create_product
###  Método de petición: POST

## Descripción
Función que permite la creación y el añadido de un nuevo producto al sistema por parte de un usuario, incluyendo toda la información y el contenido multimedia que esté asignado a este producto.

|       |                                   Entrada                                   | Salida: Error 500 - Error interno                      | Salida: Error 400                            | Salida: Error 404                          | Salida: No hay token                                      | Salida: OK 201                           |
|-------|:---------------------------------------------------------------------------:|--------------------------------------------------------|----------------------------------------------|--------------------------------------------|-----------------------------------------------------------|------------------------------------------|
|       | token                                                                       |                                                        |                                              |                                            |                                                           |                                          |
|       |  latitud,longitud,nombre,precio,estado_producto,tipo_envio,descripcion,tags |                                                        |                                              |                                            |                                                           |                                          |
| Movil | HTTP_APPMOVIL                                                               | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR) | Response(status=status.HTTP_400_BAD_REQUEST) | Response(status=status.HTTP_404_NOT_FOUND) | Response(status=status.HTTP_400_BAD_REQUEST)              | Response(status=status.HTTP_201_CREATED) |
| Web   |                                                                             | redirect('/')                                          | redirect('/')                                | redirect('/')                              | render(request, 'bookalo/index.html', {'loggedin': False} | redirect('/api/get_user_products'        |
|       |                                                                             |                                                        |                                              |                                            |                                                           |                                          |

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'latitud', descripción: Valor con hasta seis dígitos de precisión decimal correspondiente a la latitud de la posición geográfica del usuario o establecida por este.
- Clave: 'longitud', descripción: Valor con hasta seis dígitos de precisión decimal correspondiente a la longitud de la posición geográfica del usuario o establecida por este.
- Clave: 'nombre', descripción: Nombre o título que el usuario ha dado al producto.
- Clave: 'precio', descripción: El precioestablecido por el usuario en euros, con hasta dos decimales, del producto que se ha creado.
- Clave: 'estado_producto', descripción: Una de las siguientes cadenas a elegir por el usuario: "Nuevo", "Semi-nuevo", "Usado", "Antigüedad", "Roto", "Desgastado".
- Clave: 'tipo_envio', descripción: Breve comentario acerca de si el usuario puede enviar el producto a domicilio, a través de correo convencional o en mano.
- Clave: 'descripcion', descripción: Descripción que el usuario ha dado al producto.
- Clave: 'tags', descripción: Lista de nombres de tags que el usuario ha asociado al producto, ya sea mediante tags ya existentes en el sistema, como nuevas tags creadas por este.

### Meta:
- Clave: 'HTTP_APPMOVIL', descripción: Cabecera para la identificación de dispositivos móviles.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase o en la del sistema mediante el token recibido.

### Error 400
En caso de que no se encuentre alguno de los valores necesarios (los descritos anteriormente) en el body de la petición.
### Error 500
En caso de que haya habido error interno a la hora de crear un producto.
### 201 CREATED
En caso de que el producto haya sido creado satisfactoriamente en el sistema.