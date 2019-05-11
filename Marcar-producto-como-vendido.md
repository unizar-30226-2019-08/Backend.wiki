# Función que marca un producto como vendido

### URL: /api/sell_product
### Método de petición: POST



## Descripción
Función que marca el producto indicado mediante su ID como vendido, para que no se anuncie de cara al público. Además, crea las notificaciones para la valoración a ambos usuarios de la venta.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| id_chat| ID único del chat sobre el que se realiza la venta del producto |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Resultados Móvil
### Error 404
En caso de que no se encuentre el chat que se ha especificado mediante el ID.

### Error 401
En caso de que el usuario que ha realizado la petición no sea el usuario que creó el producto.

### Error 400
En caso de que se haya realizado una petición que no contenga alguno de los dos parámetros necesarios.

### 200 OK
En caso de que el producto haya sido adecuadamente marcado como vendido.

## Resultados Web
### Render a la página en la que se encontraba el usuario y error en diccionario. Posibles mensajes:
* **'Es necesario que la petición tenga el ID del producto':**
    Cuando alguno de los dos parámetros requeridos no ha sido incluido en la petición.
* **'El usuario no esta logeado o no es el dueño del producto':**
    Cuando el usuario no tiene sesión iniciada en Firebase o no ha sido encontrado en el sistema. También cuando el 
    usuario no es el dueño del producto en cuestión.
* **'El producto no se ha encontrado':**
    Cuando el producto que se ha elegido para marcar no ha sido encontrado en el sistema.
* **'El usuario no esta logeado o no se ha pasado el token':**
    Cuando el usuario no ha sido encontrado en el sistema, no tiene sesión iniciada en Firebase, o no se ha pasado el 
    token de sesión.
