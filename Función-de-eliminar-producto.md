# Función de eliminación de producto

### URL: /api/delete_product
###  Método de petición: POST

## Descripción
Método que permite la eliminación de un producto identificado con identificador **idProducto** asociado a un usuario identificado a través del uso de un token de Firebase. 

| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| token | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| idProducto   | Identificador unico de producto                   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |
## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el producto identificado con **idProducto** asociado al usuario identificado a través del token Firebase **token**. 
#### Movil
```
Response(status=status.HTTP_404_NOT_FOUND)
```
#### Web
En caso web redirige a la página de inicio.
```
return redirect('/')
```

### Error 400
En caso de que el método de petición no sea POST , que no exista la clave '**token**' en el body de la petición o que no exista el identificador de producto '**idProducto**'. 
#### Movil
```
return Response(status=status.HTTP_400_BAD_REQUEST)
```
#### Web
En caso web redirige a la página de inicio.
```
return redirect('/')
```
### Error 401
En caso de que el usuario que ha intentado borrar el producto no sea el mismo que el propietario de dicho producto. 
#### Movil
```
Response(status=status.HTTP_401_UNAUTHORIZED)
```
#### Web
En caso web redirige a la página de inicio.
```
redirect('/')
```
### 200 OK
En caso de que exista el usuario asociado al token Firebase **token** y a su vez, exista un producto identificado con **idProducto** asociado a dicho usuario y se haya conseguido eliminar el producto asociado al identificador. 
#### Movil
```
Response(status=status.HTTP_401_UNAUTHORIZED)
```
#### Web
En caso web redirige a la función 'get_user_products'
```
redirect('/api/get_user_products')
```
- get_user_products: [get_user_products](https://github.com/unizar-30226-2019-08/Backend/wiki/Funcion-de-obtener-los-productos-del-usuario)

