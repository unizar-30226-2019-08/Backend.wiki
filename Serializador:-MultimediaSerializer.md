# Función de serialización de un archivo multimedia: Foto,vídeo o archivo animado.
Se encarga de la transformación de un archivo multimedia a formato JSON.
## Campos
```
{
'uid': Identificador único de usuario que viene determinado por el token Firebase
'contenido_url': Cadena de caracteres que representa el path al documento.
'orden_en_producto : Cadena de caracteres que representa el orden del productoario
}
```
## Funciones útiles
- get_contenido_multimedia(usuario) : Devuelve **contenido_url**

