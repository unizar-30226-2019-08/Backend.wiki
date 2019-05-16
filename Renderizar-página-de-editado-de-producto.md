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

En caso de que se hayan recuperado los datos del producto pasado como parámetro pasado con el nombre de 'id_producto'. Devolverá los siguientes datos:
```
render(request, 'bookalo/edicionproducto.html', {'loggedin': logged, 
'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data,
'producto': ProductoSerializer(product).data, 'tags':serialized_tags, 'editando' : True,'tiene_notificaciones':tiene_notificaciones})
```
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'producto' : Devuelve una serialización del producto a editar. Ver ProductoSerializer,
'tags' : Devuelve los 5 tags más utilizados,
'editando' : Devuelve un booleano que indica si se quiere editar o no,
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}

```
- 'informacion_basica' : [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- 'producto': [ProductoSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)
- 'tags': [TagSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-TagSerializer)