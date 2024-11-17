## Tipo de Dispositivo
Motorola One Zoom Pantalla de 6.4" AMOLED FHD+, procesador Snapdragon 675 con 4 GB de RAM y 128 GB de almacenamiento expandible. Cámara principal cuádruple: 48 MP con OIS, 16 MP ultra gran angular, 8 MP teleobjetivo con zoom 3x y 5 MP para profundidad. Cámara frontal de 25 MP. Batería de 4000 mAh con carga rápida de 15W. Corre Android 9.0 Pie, con 4G LTE, Wi-Fi, Bluetooth 5.0, USB Type-C, NFC y sensor de huellas dactilares trasero.

## Perfilamiento
Se hace un perfilamiento con la herramienta Android Profiler y memoria (Analyze Memory Head Dump)
![image](https://github.com/user-attachments/assets/4d71d3c2-0f5e-48b0-9cb0-f92450cb08c6)



El análisis se centra en la gestión de la memoria y renderizado de interfaz. Se encuentran dos problemas:

1. Uso de la memoria - consultar la información detallada de un artista
Se observa un Retained Size de 6025 bytes para la clase PerformerDetailActivity en el perfil de memoria de Android Studio. Este valor la retención de objetos por referencia, por la actividad podrían persistir más allá de su ciclo de vida normal si no se gestiona adecuadamente.
2. Renderizado interface - consultar la información detallada de un artista
Evitar el uso de Linear Layouts anidados para mejorar el rendimiento de carga de los elementos del detalle de un artista

El detalle del análisis se documenta en los siguientes issues

## Detalle de los Issues Encontrados y Corregidos
[[MOP-002]Uso de la memoria - consultar la información detallada de un artista](https://github.com/jcastanorios/MobileSoftEngineering/issues/107)

[[MOP-001]-Renderizado interface - consultar la información detallada de un artista](https://github.com/jcastanorios/MobileSoftEngineering/issues/106)

