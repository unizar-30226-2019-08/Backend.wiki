# Función que edita el contenido de un producto ya creado.

### URL: /api/edit_product
### Método de petición: POST, GET



## Descripción
Función que recoge todos los valores que se quieren editar del producto, y lo edita.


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
| id_producto| ID único del producto que se quiere editar |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Resultados Móvil

### Error 400
En caso de que se haya realizado una petición que no contenga alguno de parámetros necesarios, o esté alguno mal introducido.

### Error 404
En caso de que no se encuentre el producto que se ha especificado mediante el ID, o el usuario que lo quiere modificar.

### Error 500
En caso de que haya habido error interno a la hora de crear un producto.

### 200 OK
En caso de que el producto haya sido correctamente editado.

## Resultados Web
En caso de que el producto haya sido correctamente editado.
```
redirect('/api/get_user_products')
```

En caso de que se haya producido algún error.
```
redirect('/')
```

En caso de que se hayan recuperado los datos del producto pasado como parámetro pasado con el nombre de 'id_producto'. Devolverá los siguientes datos:
```
render(request, 'bookalo/perfilusuario.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer(fetch_user2).data , 'productos_favoritos':serializer_favs.data, 'productos' : serializer.data , 'valoraciones': usuario_getvaloraciones(user_uid), 'coincidentUser': False})
```
```
{'loggedin': True, 
'informacion_basica' : Devuelve una serialización del usuario que ha realizado la petición. Ver UserProfileSerializer , 
'productos_favoritos': Devuelve una serialización de los productos favoritos del usuario ver ProductoSerializerList,
'productos' : Devuelve una serialización de los productos favoritos del usuario. Ver ProductoSerializerList,
'valoraciones': Devuelve una serialización de las valoraciones de un usuario. ValidacionEstrellaSerializer, 
'coincidentUser': True 
}

```
No terminado