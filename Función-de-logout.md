# Función para eliminar de las cookies el token

### URL: /logout
###  Método de petición: POST, GET

## Descripción
Función específica que cierra la sesión del usuario por completo en Web, y que elimina el objeto temporal de sesión de FCM.

## Parámetros de la petición

| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| token_fcm | Parámetro para la aplicación móvil que representa el token FCM del dispositivo desde el que se está cerrando sesión |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |


## Valores de retorno de la petición
No existe retorno para esta función.

### 200 OK
En caso de que todo haya funcionado adecuadamente y la sesión haya quedado correctamente cerrada

### 500 INTERNAL SERVER ERROR
En caso de que algo haya ido mal al borrar el objeto temporal de Sesión. Además se retornará un diccionario JSON con el siguiente aspecto:
```
{
    'error':"Something went wrong while deleting the session"
}
```