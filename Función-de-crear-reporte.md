# Función para crear un reporte a un usuario determinado

### URL: /api/create_report
###  Método de petición: POST

## Descripción
Función que crea un reporte a un usuario determinado de la aplicación.

## Parámetros de la petición
### Body:
- Clave: 'token', descripción: Token temporal de sesión dado por el servicio de autenticación de Firebase Auth.
- Clave: 'uid', descripción: uid del usuario a reportar generado por firebase y almacenado en la base de datos.
- Clave: 'comentario', descripción: Causa del reporte.

## Valores de retorno de la petición

### Error 404
En caso de que no se encuentre el usuario a reportar en la base de datos.

### Error 400
En caso de que el método de petición no sea POST, o que no exista la clave 'token', 'uid' o 'comentario' en el body de la petición..

### 201 CREATED
En caso de que se haya creado el reporte con éxito.
Se devolverá ademas un diccionario de datos JSON con la siguiente apariencia:
```
{
    "usuario_reportado":"Usuario que ha sido reportado",
    {
            "uid":"uid_del_usuario_generado_por_firebase",
            "nombre":"nombre_del_usuario_dado_por_firebase_o_cogido_del_email",
            "ciudad":"ciudad_en_la_que_se_registró_o_reside_el_usuario",
            "conectado":true o false //dependiendo si el usuario se ha conectado en los últimos 5 minutos,
    },
    "causa":"Causa del reporte"
}
```