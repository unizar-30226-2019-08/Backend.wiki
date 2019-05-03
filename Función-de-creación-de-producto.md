# Función de creación de un nuevo producto

### URL: /api/create_product
###  Método de petición: POST

## Descripción
Función que permite la creación y el añadido de un nuevo producto al sistema por parte de un usuario, incluyendo toda la información y el contenido multimedia que esté asignado a este producto.

## Parámetros de la petición

### Body:
| Clave           | Descripción                                                                                         |   |
|-----------------|-----------------------------------------------------------------------------------------------------|---|
| token           | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |   |
| files           | Conjunto de directorios asociados a los diferentes productos                                        |   |
| latitud         | Decimal que representa la latitud en el eje terrestre                                               |   |
| longitud        | Decimal que representa la longitud en el eje terrestre                                              |   |
| nombre          | Cadena de caracteres asociados aun producto                                                         |   |
| precio          | Decimal que representa el precio de un producto                                                     |   |
| estado_producto | Cadena de caracteres que indica el estado de un producto                                            |   |
| tipo_envio      | Cadena de caracteres que indica el tipo de envio                                                    |   |
| descripción     | Cadena de caracteres que designa la descrición del producto                                         |   |
| Tags            | Conjunto de tags de tipo tags asociados a un producto                                               |   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario dentro de la base de datos de Firebase o en la del sistema mediante el token recibido.
#### Movil
```
Response(status=status.HTTP_404_NOT_FOUND)
```
#### Web
```
redirect('/')
```
### Error 400
En caso de que no se encuentre alguno de los valores necesarios (los descritos anteriormente) en el body de la petición.

#### Movil
```
Response(status=status.HTTP_400_BAD_REQUEST)
```

#### Web
```
redirect('/')
```
### Error 500
En caso de que haya habido error interno a la hora de crear un producto.

#### Movil

```
(status=status.HTTP_500_INTERNAL_SERVER_ERROR)
```
#### Web
```
redirect('/')
```
### 201 CREATED
En caso de que el producto haya sido creado satisfactoriamente en el sistema.

#### Movil
```
Response(status=status.HTTP_201_CREATED)
```
#### Web
```
redirect('/api/get_user_products')
```
