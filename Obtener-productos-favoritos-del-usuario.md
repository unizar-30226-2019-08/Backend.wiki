# Función para obtener los productos favoritos del usuario

### URL: /api/get_favorites
###  Método de petición: POST



## Descripción
Función específica de móvil que devuelve los productos favoritos de un usuario, incluyendo paginación optativa.


## Parámetros de la petición
### Body

| Clave | Descripción |
| ----- | ----------- |
| token | Token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| ultimo_indice | Último número de elemento que recibió el cliente |
| elementos_pagina | El número de elementos que se desea recibir en la página que se va a cargar |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

### Error 400
En caso de que el token no haya sido incluido en la petición.

### Error 404
En caso de que no se encuentre el usuario en el sistema, o no se encuentren sus productos favoritos mediante su UID.

### 200 OK
En caso de que se encuentren los productos favoritos del usuario sin problema alguno. Además se retornará un diccionario JSON con la siguiente apariencia:

```
{
    "productos_favoritos": [
        {
            "pk": "El id del producto",
            "le_gusta": "true o false en base a si le gusta el producto al usuario o no",
            "vendido_por": {
                "uid": "UID de Firebase del usuario",
                "nombre": "Nombre del usuario dentro del sistema",
                "ciudad": "Ciudad en la que se encuentra el usuario o en la que se registro",
                "conectado": "Si el usuario ha realizado alguna peticion al servidor en los ultimos cinco minutos",
                "imagen_perfil": "Enlace a la imagen de perfil del usuario",
                "media_valoraciones": "Media de valoraciones del usuario. -1 si no tiene",
                "ultima_conexion": "Fecha y hora de la ultima conexion del usuario"
            },
            "info_producto": {
                "pk": "ID del producto",
                "nombre": "Nombre que el usuario asigno al producto",
                "precio": "Numero decimal de hasta dos digitos decimales que indica el precio del producto",
                "estado_producto": "Tres valores posibles: EleccionEstadoProducto.Nuevo, EleccionEstadoProducto.Seminuevo y EleccionEstadoProducto.Usado",
                "estado_venta": "Indica si el producto esta a la venta o no",
                "valoracion_media_usuario": "Valor medio de las valoraciones que ha recibido el usuario",
                "latitud": "Latitud geografica en la que fue creada el producto",
                "longitud": "Longitud geografica en la que fue creada el producto",
                "tipo_envio": "Indica si el vendedor envia a domicilio o no",
                "descripcion": "Descripcion del producto",
                "tiene_tags": [
                    {
                        "nombre": "Nombre que recibio la tag al crearse"
                    },
                ],
                "num_likes": "Numero de likes que tiene el producto",
                "contenido_multimedia": [
                    {
                        "contenido_url": "URL relativa del contenido multimedia asociado"
                    }
                ],
                "isbn": "ISBN del producto si procede, si no es una cadena vacia"
            }
        }
    ]
}
```