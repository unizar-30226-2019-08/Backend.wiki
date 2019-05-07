# Función para encontrar loas valoraciones que ha recibido un usuario

### URL: /api/get_ratings
###  Método de petición: POST



## Descripción
Función que devuelve la lista de valoraciones que han sido realizadas hacia un usuario concreto,


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| uid | UID del usuario del que se quiere hacer 'fetch' de las valoraciones. Opcional: si no está, se tratarán de coger las valoraciones del usuario que ha realizado la petición |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

### Error 400
En caso de que el campo 'uid' estuviera vacío y no se encuentre el usuario dentro de la base de datos de Firebase mediante el token recibido. 

### Error 404
En caso de que no se encuentren las valoraciones del usuario seleccionado

### 200 OK
En caso de que se encuentren las valoraciones correspondientes al usuario del que se están pidiendo. Además se devolverá un diccionario JSON con el siguiente aspecto:

```
{
    'valoraciones': [
        {
            'pk': Identificador único de la valoración estrella que se le da a un producto.
            'estrellas': Entero relativo a la puntuación dada
            'comentario': Cadena de caracteres dónde un usuario refleja la opinión sobre un producto.
            'timestamp': Dato de tipo fecha que refleja la fecha en la que se hizo la valoración
            'usuario_que_valora': Usuario al cual se refiere la valoración.
            'producto_asociado': Producto al cual va dirigida la valoración.
        },]
}
```
- 'usuario_que_valora' : [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)