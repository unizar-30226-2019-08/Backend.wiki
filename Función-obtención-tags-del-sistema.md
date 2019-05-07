# Función que devuelve todos los tags que existen en el sistema, ordenadas por número de usos

### URL: /api/get_tags
###  Método de petición: POST



## Descripción
Función que devuelve la lista de tags que existen en el sistema, ordenadas mediante el número de veces que estas han aparecido en los productos que han subido los usuarios.


## Parámetros de la petición
Ningún parámetro es necesario

### Error 404
En caso de que no se encuentren las tags o falle parte del proceso de búsqueda de las tags.

### 200 OK
En caso de que se encuentren las tags contenidas dentro del sistema. Además se devolverá un diccionario JSON con el siguiente aspecto:

```
{
    'tags': [
        {
            'nombre': Nombre de la tag
        },]
}
```