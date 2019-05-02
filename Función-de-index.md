# Función de Login y creación de index del sistema

### URL: /api/index
###  Método de petición: POST,GET

## Descripción
Funcón que muestra la página principal del sistema mostrando la información del usuario y de los productos en caso de estar registrado más relevante.

|                  |    Entrada    | Salida: Error 500                                                                                                                                                  | Salida: 200 OK                                                                                                                                                   |
|------------------|:-------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|                  | token         |                                                                                                                                                                    |                                                                                                                                                                  |
| Movil            | HTTP_APPMOVIL | Response(status=status.HTTP_500_INTERNAL_SERVER_ERROR)                                                                                                             | Response({'productos': serializer.data}, status=status.HTTP_200_OK)                                                                                              |
| Web(logueado)    |               | render(request, 'bookalo/index.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer, 'productos_favoritos':productos favoritos, 'productos': []} | render(request, 'bookalo/index.html', {'loggedin': True, 'informacion_basica' : UserProfileSerializer, 'productos_favoritos':favoritos, 'productos': productos}) |
| Web(no logueado) |               | render(request, 'bookalo/index.html', {'loggedin': False, 'productos': []})                                                                                        | render(request, 'bookalo/index.html', {'loggedin': False, 'productos': productos_})                                                                              |

- informacion_basica: [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- productos_favoritos: [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)
- producto: [ProductSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
### Meta:
- Clave: 'HTTP_APPMOVIL', descripción: Cabecera para la identificación de dispositivos móviles.

## Retorno de la petición

### Error 500 
Error interno de servidor or cualquier circunstancia durante la ejecucción de la función.

En caso de móvil devuelve una respuesta marcando el error en caso de web devuelve un render a index con los siguientes parámtros:

- Si el usuario está logueado:
```
{
'loggedin': True, 
'informacion_basica' : Serialización del usuario, 
'productos_favoritos': Serialización de los productos favoritos del usuario. 
'productos': []
}
```
- Si el usuario no está logueado:
```
{
'loggedin': True,  
'productos': []
}
```

### 200 OK
En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.En caso móvil devolvera una respuesta con los siguientes parametros:
```
{
'productos': Serialización de productos
}
```
En caso de web se devolverá la siguientne información:
- Si el usuario está logueado:

```
{'loggedin': True, 
'informacion_basica' : Serialización de un usuario
'productos_favoritos': Serialización de los productos favoritos asociados a un usuario 
'productos': Serialización de los productos
}
```
- Si el usuario no está logueado:

```
{
'loggedin': False, 
'productos': Serialización de los productos asociados.
}
```