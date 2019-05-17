# Función para conseguir los datos de un libro mediante su ISBN

### URL: api/get_info_isbn
###  Método de petición: POST,GET

## Descripción
Función que devuelve los datos más relevantes de un libro según su ISBN



## Parámetros de la petición

| Clave | Descripción                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| isbn  | Identificador de un libro de 10 o 13 números                                                            |


## Valores de retorno de la petición

## Resultados Móvil

### Error 404
En caso de que no se haya podido encontrar información acerca del libro con el ISBN introducido.

### 200 OK
En caso de que se haya podido encontrar información relevante acerca del libro a buscar.

```
{
    "Titulo": String con el título del libro,
    "Descripcion": String con una descripción del libro, que contiene un resumen/sinopsis, autor/es, páginas,idioma y categorías,
    "url_imagen":String con la dirección url de una imagen de la portada del libro
}
```
