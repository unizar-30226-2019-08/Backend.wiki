# Función que marca un producto como vendido

### URL: /api/edit_product_render
### Método de petición: POST, GET



## Descripción
Función que recoge el producto que se quiere editar, y renderiza el html de editado de producto.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| id_producto| ID único del producto que se quiere marcar como vendido |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Resultados Móvil
### Error 404
En caso de que no se encuentre el producto que se ha especificado mediante el ID.

### Error 401
En caso de que el usuario que ha realizado la petición no sea el usuario que creó el producto.

### Error 400
En caso de que se haya realizado una petición que no contenga alguno de los dos parámetros necesarios.

### 200 OK
En caso de que el producto haya sido adecuadamente marcado como vendido.

## Resultados Web