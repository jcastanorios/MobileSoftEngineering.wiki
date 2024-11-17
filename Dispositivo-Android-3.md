## Tipo de Dispositivo
Ficha técnica del Motorola Edge 30: Motorola Edge 30, Dimensiones y peso: 15,94 x 7,42 x 0,68 cm, 155 gramos, Pantalla: OLED de 6,5", FullHD+ con HDR10+, 144 Hz de tasa de refresco, Procesador: Qualcomm Snapdragon 778G+, Memoria RAM: 8 GB, Almacenamiento: 256 GB, Batería: 4.020 mAh, Carga rápida de 33 W, Cámara frontal: 32 Mpx (f/2,4), Cámaras traseras: Principal de 50 Mpx (f/1,8), Gran angular de 50 Mpx (f/2,2) y 114º, Profundidad de 2 Mpx (f/2,4), Sistema operativo: Android 13, Conectividad: 5G, WiFi 6, Bluetooth 5.2, Dual SIM.

## Perfilamiento
Se hace un perfilamiento con la herramienta Android Profiler y memoria (Track Memory Consumption)
![image](https://github.com/user-attachments/assets/d6698514-0efb-448a-ae77-8fe596bde289)



El análisis se centra en la gestión de la memoria. Se encuentran un problema:

1. Uso inadecuado de memoria por objetos de tipo Album

Los objetos de clase tipo Album no se están liberando adecuadamente para ser limpiados por el garbage collector. Lo cual causa crecimiento de memoria.
Se identifica que en cada actualización de los datos de Album se crea una nueva instancia de AlbumAdapter.
Esto reemplaza adaptador existente y puede causar retención innecesaria a los datos anteriores
No se limpia el Adaptador en onDestroyView

El detalle del análisis se documenta en los siguientes issues

## Detalle de los Issues Encontrados y Corregidos
[MOP-0003 Uso inadecuado de memoria por objetos de tipo Album](https://github.com/jcastanorios/MobileSoftEngineering/issues/110)


