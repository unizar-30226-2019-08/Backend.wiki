# Función de serialización de la vadicación estrella de un producto.
Se encarga de la transformación de la validación estrella de un usuario a formato JSON.
## Campos

```
{
'pk': Identificador único de la valoración estrella que se le da a un producto.
'estrellas': Entero relativo a la puntuación dada
'comentario': Cadena de caracteres dónde un usuario refleja la opinión sobre un producto.
'timestamp': Dato de tipo fecha que refleja la fecha en la que se hizo la valoración
'usuario_que_valora': Usuario al cual se refiere la valoración.
'producto_asociado': Producto al cual va dirigida la valoración.
}
```
- 'usuario_que_valora':  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'producto_asociado': [MiniProductoSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-MiniProductoSerializer)
## Funciones útiles
- get_producto_asociado(Objeto) : Devuelve *Producto* asociado a la valoración.
