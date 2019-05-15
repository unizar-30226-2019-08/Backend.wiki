# Función de serialización de una Lista de Productos
Se encarga de la transformación de una lista de productos a JSON.
## Campos
```
{
'pk': identificador único de la lista de productos.
'le_gusta' : Contiene verdad o falso si le gusta al usuario respectivo.
'vendido_por': Serialización del usuario que ha subido el producto.
'info_producto': Serialización del producto a vender.
}
```
- 'vendido_por' :  [UserSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-UserSerializer)
- 'info_producto' : [ProductoSerializer](https://github.com/unizar-30226-2019-08/Backend/wiki/Serializador:-ProductoSerializer)

## Funciones
- get_le_gusta() : Devuelve verdad si y solo el usuario le ha dado me gusta previemente.
- get_info_product(): Busca el producto en la base de datos y lo devuelve como un serializador

