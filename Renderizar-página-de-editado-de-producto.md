# Función que marca un producto como vendido

### URL: /api/edit_product_render
### Método de petición: POST, GET



## Descripción
Función que recoge el producto que se quiere editar, y renderiza el html de editado de producto.


## Parámetros de la petición
### Parámetros

| Clave | Descripción |
| ----- | ----------- |
| id_producto| ID único del producto que se quiere editar |

### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |

## Resultados Web
### Render a la página para editar el producto y error en diccionario. Posibles mensajes:
* **'El producto no es de ese usuario':**
    Cuando el usuario no es el dueño del producto en cuestión.
* **'El producto no se ha encontrado':**
    Cuando el producto que se ha elegido para editar no ha sido encontrado en el sistema.
* **'El usuario no esta logeado':**
    Cuando el usuario no tiene sesión iniciada en Firebase o no ha sido encontrado en el sistema. También cuando el 
    usuario no es el dueño del producto en cuestión.