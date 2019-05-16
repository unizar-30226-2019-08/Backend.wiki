# Función encargada de realizar un render a la política de privacidad

### URL: /privacypolicy
###  Método de petición: POST,GET

## Descripción
Devuelve un render a 'privacypolicy.html'

## Parámetros de la petición
No requiere de parámetros

## Retorno de la petición
Devuelve un render a 'privacypolicy.html'
### Usuario no logueado
```
{
'loggedin': False
}
```
### Usuario logueado en el sistema
```
{
'loggedin': logged, 
'informacion_basica' : Serialización de usuario
'tiene_notificaciones': Booleano que indica si el usuario tiene notificaciones pendientes o no.
}
- 'informacion basica':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
```
