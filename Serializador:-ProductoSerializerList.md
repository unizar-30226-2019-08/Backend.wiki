# Función de serialización de un Producto
Se encarga de la transformación de un producto a JSON.
## Campos
```
{
'pk': identificador único de la lista de productos.
'le_gusta' : Contiene verdad o falso si le gusta al usuario respectivo.
'vendido_por': Serialización del usuario que ha subido el producto.
'info_producto': Serialización del producto a vender.
'distancia': Entero que representa la distancia en kilometros del usuario con respecto el producto en cuestión, o el string "No logeado" si el usuario no esta logeado.
}
```
- 'vendido_por' :  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'info_producto' : [ProductoSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

## Funciones
- get_le_gusta() : Devuelve verdad si y solo el usuario le ha dado me gusta previemente.
- get_info_product(): Busca el producto en la base de datos y lo devuelve como un serializador ProductoSerializer.
- get_distancia(): Devuelve un entero que representa la distancia en kilometros del usuario con respecto el producto en cuestión, o el string "No logeado" si el usuario no esta logeado.

