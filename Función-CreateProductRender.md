# Función para guardar en favoritos y dar un like a un producto por parte de un usuario.

### URL: create_product
###  Método de petición: POST,get

## Descripción
Función que se encarga del visualizado de la creación de un producto nuevo


## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |



### Usuario no logueado en el sistema o no existe el token
En caso de que el usuario no se encuentre identificado en el sistema o no exista el token. Devuelve una respuesta con los siguientes parámetos:
``` 
render(request, 'bookalo/nuevoproducto.html', {'loggedin': logged, 'productos': []})
```
``` 
{
'loggedin': logged, 
'productos': []
}
```

### Usuario logueado en el sistema
El usuario se encontraba registrado en el sistema y se ha podido devolver una respuesta correcta con sus productos favoritos.
```
render(request, 'bookalo/nuevoproducto.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos':serializer_favs.data,'productos': [],'tiene_notificaciones':tiene_notificaciones})
```
```
 {'loggedin': logged, 
'informacion_basica' : Serialización del usuario identificado por el token , 
'productos_favoritos': Serialización con los productos favoritos,
'productos': []
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- 'información_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
