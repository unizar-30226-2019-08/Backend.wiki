# Función de Login y creación de usuarios mediante login social

### URL: /api/login
###  Método de petición: POST,GET

## Descripción
Función que permite el inicio de sesión y el registro de usuarios haciendo uso del login social que provee Google a través de Firebase.

## Parámetros de la petición
### Body

| Clave     | Descripción                                                                      |
|-----------|----------------------------------------------------------------------------------|
| token     | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| latitud   | Decimal que indica la latitud a la cual se encuentra el usuario                  |
| longitud  | Decimal que indica la longitud a la cual se encuentra el usuario                 |
| fcm_token | Token Firebase Cloud Messaging para el posterior uso del chat                    |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Retorno de la petición
- retorno : [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)

### Error 401
En caso de que el usuario este tenga prohibido el uso de su cuenta debido a un bloqueo por acumulación de reportes.

#### Movil
```
response(retorno, status=status.HTTP_401_UNAUTHORIZED).'})
```
#### Web
```
return HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'error' : 'El usuario esta baneado.'})
```
```
{'error' : 'El usuario esta baneado.'}
```


### Error 404
En caso de que no se haya encontrado al usuario , devuelve un response indicando error 404.

#### Movil
```
Response(status=status.HTTP_404_NOT_FOUND)
```

#### Web
```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'error' : 'El usuario no existe.'})
```
```
{'error' : 'El usuario no existe.'}
```

### Error 400
En caso de que el método de petición no sea POST y que se trate de una petición de móvil, en caso de web devolverá como respuesta la página anterior.
#### Movil
```
Response(status=status.HTTP_400_BAD_REQUEST)
```

#### Web
```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), {'error' : 'Token no recibido.'})
```
```
{'error' : 'Token no recibido.'}
```

### 200 OK
En caso de que el usuario ya exista en la base de datos del servidor, y sea un Login.

#### Movil
```
esponse(retorno, status=status.HTTP_200_OK)
```

#### Web
Devuelve un redirect a la página index
```
HttpResponseRedirect(request.META.get('HTTP_REFERER', '/'), retorno)
```
