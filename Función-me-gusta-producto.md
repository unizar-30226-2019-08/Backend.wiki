# Función para guardar en favoritos y dar un like a un producto por parte de un usuario.

### URL: /api/like_product
###  Método de petición: POST

## Descripción
Función que permite que el usuario de me gusta a un producto concreto y este se guarde en su lista de favoritos, para que pueda acceder fácilmente a este desde su perfil.


## Parámetros de la petición
### Body (todos los parámetros se presuponen del tipo string:

| Clave      | Descripción                                                                      |
|------------|----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth. |
| idProducto | identificador numérico asociado a un producto concreto de un usuario concreto.   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |
## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el producto indicado por la petición o que el usuario que está realizando la petición no tenga una sesión iniciada en el sistema o no exista. 
#### Movil
``` 
Response(status=status.HTTP_404_NOT_FOUND)
```
#### Web
En caso de web redirige a la página de inicio.
``` 
redirect('/')
```

### Error 400
En caso de que el método de petición no sea POST o que no exista alguno de los parámetros necesarios en el body de la petición. 
#### Movil
``` 
Response(status=status.HTTP_400_BAD_REQUEST)
```
#### Web
En caso de web redirige a la página de inicio.
``` 
redirect('/')
```

### 200 OK
En caso de que tanto el producto como el usuario sean correctos y se haya procesado la petición correctamente.

#### Movil
``` 
Response(status=status.HTTP_200_OK)
```
#### Web
En caso de web redirige a la funcion '/api/get_user_profile'
``` 
redirect('/api/get_user_profile')
```
- get_user_profile: [get_user_profile](https://github.com/unizar-30226-2019-08/Backend/wiki/Funcion-para-obtener-el-perfil-de-un-usuario) 
