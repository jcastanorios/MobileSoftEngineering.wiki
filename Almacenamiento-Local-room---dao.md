### Buena práctica implementada
Una de las mejores opciones para almacenar información localmente en cachés es optar por una base de datos local. Hacer esto permite que la información en memoria sea almacenada con esquemas relacionales complejos y permite, a su vez, que el manejo de esta información esté a cargo de una tecnología sólida para bases de datos como lo es SQLite.

Adicionalmente, utilizar Room en una aplicación Android es la opción que más se ajusta al resto de la arquitectura de Jetpack, por lo que será considerablemente mucho más sencillo utilizar los mismos esquemas de información para todas las partes de la aplicación que lo requieren.

### Beneficios
* Se disminuye el llamado a Apis Rest que pueden ser costosos en términos de desempeño de aplicación
* Permite que la aplicación pueda seguir operando en modo desconectado de Internet

### Evidencias en aplicación.
1. Se implementan los objetos Dato para Album, Collector y Repository
![image](https://github.com/user-attachments/assets/acf71d2f-ef60-4573-b348-7be6e6960051)
2. Implementación de Modelos con Dao

![image](https://github.com/user-attachments/assets/06df7636-fc5d-4f4a-a61a-70800f4ff591)

3. Implementación en los repositorios de llamado a cache antes que al API
![image](https://github.com/user-attachments/assets/f31fa55e-3080-4dfd-a0be-57797d96853a)

### Comportamiento en aplicación.
Cuando se accede a las funcionalidades de listar albumnes , listar coleccionista y listar Artistas por primera vez se consulta por API y se cachea la información. En la segunda llamada se accede al cache.



