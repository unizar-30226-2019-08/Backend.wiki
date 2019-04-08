# Estructuración de ficheros del servidor

![](https://i.imgur.com/eF4RuSf.png)

## views.py
Este fichero contiene la lógica de la API REST implementada en el backend de la aplicación Bookalo. Realiza uso de los modelos y los serializadores para lanzar respuestas REST a frontend móvil, y renderizados HTML a frontend web.

## admin.py (ambos)
Estos ficheros contienen lógica extra para el mejor visualizado del modelo de datos en el panel administrativo de Django, cuando el servidor se encuentra en modo Debug.

## apps.py
Fichero que se encarga de la gestión de la aplicación 'bookalo' dentro del proyecto Django, y que configura la estructura de ficheros adecuadamente para que la carpeta interna 'bookalo' sea reconocida como una aplicación del proyecto.

## models.py
Fichero encargado de almacenar en forma de clases de Python, el modelo relacional de la base de datos, con los campos y relaciones necesarias para representar con gran precisión el modelo de datos entidad-relación diseñado. Ademas, ofrece la capa de abstracción de la base de datos física, proporcionando métodos de alto nivel para el acceso a los datos, que se llaman de manera independiente al gestor de BBDD utilizado.

## pyrebase_settings.py
Fichero que contiene la configuración para el uso de Firebase Auth, y que crea los objetos necesarios del paquete Pyrebase para que puedan ser incluidos y utilizados fácilmente en el resto de módulos del backend.

## serializers.py
Fichero en el que se encuentra la lógica para transformar los objetos Python a diccionarios JSON (serializados) para que puedan ser devueltos tanto a Frontend Web, como a Frontend Movil. Este fichero hace uso del modulo Python Django REST Framework, que ofrece una capa de abstracción para la fácil creación de APIs REST dentro de un proyecto Django.

## tests.py
Fichero que contiene los tests unitarios que se utilizan para realizar las pruebas del servidor.

## urls.py
Fichero que establece las rutas o enlaces bajo los que quedaran visibles las funciones del fichero views.py, de cara al cliente web y al cliente móvil. El fichero urls.py que se encuentra bajo el directorio 'bookalo' establece los enlaces mencionados anteriormente, mientras que el fichero urls.py que cae bajo el directorio 'bookalobackend' se encarga de gestionar las URLs a nivel de proyecto, y se utiliza exclusivamente para establecer la URL del panel administrativo de Django y para hacer include de las URLs de las aplicaciones que subyacen en el servidor (como bookalo).

## wsgi.py
Fichero que se encarga de la configuración del proyecto Django como aplicación WSGI para poder ser puesto en produccion.