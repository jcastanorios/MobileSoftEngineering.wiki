### Buena práctica implementada
Una de las buenas prácticas para evitar bloqueos ANR en el hilo principal es el uso de corrutinas. Las corrutinas permiten ejecutar proceso fuera del hilo principal y evitar bloqueo de aplicación.
En la aplicación se utilizaron corrutinas para el llamado de manera asíncrona a los API rest.

### Beneficios
* Evitar bloqueos del hilo principal por procesos pesados como los llamados al API Rest.


### Evidencias en aplicación.
1. Uso de funciones Suspend Asincronas con Retrofit para el llamado a los API rest en los servicios de Album, Banda, Coleccionista y Músico
![image](https://github.com/user-attachments/assets/8a0579e9-0062-495a-b2b3-87c3534bce3a)

### Comportamiento en aplicación.
Cuando se hacen llamados a los API los llamados se realizan de forma asíncrona y no hay bloqueo de la interfaz de usuario.



