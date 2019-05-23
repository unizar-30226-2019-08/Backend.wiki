# Función de eliminación de producto

### URL: /api/delete_chat
###  Método de petición: POST

## Descripción
Método que permite la eliminación de un chat identificado con identificador **idChat** asociado a un usuario identificado a través del uso de un token de Firebase. 

| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| token | token de acceso de sesión de Firebase. Token temporal de 1h de duración, y que autentica al usuario |
| idChat   | Identificador unico de un chat                   |

### Headers
En caso de que la petición se realice desde la aplicación móvil, debe introducirse el siguiente header.

| Clave | Descripción |
| ----- | ----------- |
| appmovil | Header HTTP con valor 'true', limitado al uso por la aplicación móvil, para que el servidor pueda saber el formato en el que tiene que retornar la información. |
## Valores de retorno de la petición

## Resultados Móvil

### Error 404
En caso de que no se encuentre el chat identificado con **idChat**. 

### Error 400
En caso de que el método de petición no sea POST , que no exista la clave '**token**' en el body de la petición o que no exista el identificador de producto '**idChat**'. 

### Error 401
En caso de que el usuario que ha intentado borrar el chat no sea un participante del mismo. 

### 200 OK
En caso de que exista el usuario asociado al token Firebase **token** y a su vez, exista un chat identificado con **idChat** y se haya conseguido indicar la eliminación por parte del usuario del chat asociado al identificador. 

## Resultados Web
En el caso de que se haya producido algún error, se redirige al index
```
return redirect('/')
```

En caso de que exista el usuario asociado al token Firebase **token** y a su vez, exista un chat identificado con **idChat** y se haya conseguido indicar la eliminación por parte del usuario del chat asociado al identificador, se redirige a la función get_chats.
```
redirect('/api/get_chats')
``` 

- get_chats: [get_chats](https://github.com/unizar-30226-2019-08/Backend/wiki/Funci%C3%B3n-Get-Chats)

- index: [index](https://github.com/unizar-30226-2019-08/Backend/wiki/Funci%C3%B3n-de-index)
