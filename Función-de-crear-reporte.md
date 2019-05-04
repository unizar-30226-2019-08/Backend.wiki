# Función para crear un reporte a un usuario determinado

### URL: /api/create_report
###  Método de petición: POST

## Descripción
Función que crea un reporte a un usuario determinado de la aplicación.



## Parámetros de la petición

| Clave      | Descripción                                                                       |
|------------|-----------------------------------------------------------------------------------|
| token      | Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.  |
| uid        | uid del usuario a reportar generado por firebase y almacenado en la base de datos |
| causa      | Cadena de caracteres que indica la causa asociada al reporte                      |
| comentario | Cadena de caracteres que indica el comentario asociado al reporte                 |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |

## Valores de retorno de la petición

### Error 404

En caso de que no se encuentre el usuario a reportar en la base de datos.
#### Movil
```
Response(status=status.HTTP_404_NOT_FOUND)
``` 
#### Web
En caso de web manda un redirect a la pagina de inicio '/'
```
redirect('/')
``` 
 
### Error 400
En caso de que el método de petición no sea POST, o que no exista la clave 'token', 'uid' o 'comentario' en el body de la petición.
 
#### Movil
```
Response(status=status.HTTP_400_BAD_REQUEST)
```
#### Web
En caso de web manda un redirect a la raíz '/'
```
redirect('/')
``` 

### 201 CREATED
En caso de que se haya creado el reporte con éxito.
#### Móvil
```
Response(status=status.HTTP_201_CREATED)
```

#### Web
Se redirecciona a la función 'get_user_profile'
```
redirect('/api/get_user_profile')
``` 
- get_user_profile: [get_user_profile](https://github.com/unizar-30226-2019-08/Backend/wiki/Funcion-para-obtener-el-perfil-de-un-usuario) 

 