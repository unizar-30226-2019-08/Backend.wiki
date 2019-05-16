# Función de creación de chat

### URL: /api/create_chat
###  Método de petición: POST

## Descripción
Método que permite la creación de un chat entre dos usuarios registrados para un producto en concreto. Uno de ellos, será identificado a través del uso del token Firebase '**token**' y el otro será identificado por su identificador '**uidUsuario**'. Finalmente, el producto deberá de ser identificado a través de identificador '**idProducto**'.

## Parámetros de la petición

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| uidUsuario | Identificador único de usuario en el modelo de datos.                            |
| idProducto | identificador numérico asociado a un producto concreto de un usuario concreto.   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Valores de retorno de la petición

### Error 400
En caso de que no exista la clave '**token**' en el body de la petición , que no exista el identificador de producto '**idProducto**' o que no exista el identificador de usuario '**uidUsuario**'.  
#### Móvil

```
Response(status=status.HTTP_400_BAD_REQUEST)
```

#### Web
En caso de web manda un redirect a la raíz '/'
```
redirect('/')
```

### Error 404
En caso de que no exista no exista alguno de los usuarios o productos en la base de datos del sistema.

#### Móvil

```
Response(status=status.HTTP_404_NOT_FOUND)
```
 
#### Web
En caso de web manda un redirect a la raíz '/'
```
redirect('/')
```
### usuario no logueado
En caso de que el usuario no se encuentre logueado

#### Móvil
Devuelve un error de tipo 401
```
Response(status=status.HTTP_401_UNAUTHORIZED)
```
 
#### Web
En caso de web manda un diccionario de datos con la siguiente respuesta y parámetros:
```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'loggedin': logged, 'error':'El usuario no tiene sesión iniciada'})
```
```
{
'loggedin': logged, 
'error':'El usuario no tiene sesión iniciada'
}
```


### 201 CREATED
En caso de que exista el usuario asociado al token Firebase **token** y a su vez, exista un producto identificado con **idProducto** asociado a dicho usuario y un segundo usuario identificado por **uidUsuario** crea una instancia de chat en la base de datos del sistema. 
#### Móvil
```
Response({'chat_creado':ChatSerializer(chat).data}, status=status.HTTP_201_CREATED)
```
- ChatSerializer: [ChatSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ChatSerializer)
 
#### Web
En web manda un diccionario de datos con la siguiente respuesta
```
HttpResponseRedirect('bookalo/chat.html', {'loggedin': logged, 'informacion_basica' : UserProfileSerializer(user).data , 'productos_favoritos': serializer_favs.data, 'chat_cargado': str(chat.pk), 'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no})
```

```
{
'loggedin': logged, 
'informacion_basica' : Serialización del usuario identificado por el token 
'productos_favoritos': Serialización de productos favoritos, 
'chat_cargado': Cadena de caracteres que guarda el identificador único de chat
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no
}
```
- 'informacion_basica': [UserProfileSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserProfileSerializer)
- 'productos_favoritos': [ProductoSerializerList](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializerList)

