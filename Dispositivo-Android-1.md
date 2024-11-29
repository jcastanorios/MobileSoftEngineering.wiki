## Tipo de Dispositivo
Samsung Galaxy A54: Pantalla Super AMOLED de 6.4” con resolución FHD+ y tasa de refresco de 120 Hz. Procesador Samsung Exynos 1380 acompañado de 6 GB de RAM y almacenamiento interno de 128 GB. Configuración de cámara trasera triple: principal 50 Megapixel. Cámara frontal de 32 MP. Batería de 5000 mAh. Corre Android 14, con conectividad Wi-Fi, Bluetooth 5.0, FM Radio, NFC y sensor de huellas dactilares bajo pantalla.

## Perfilamiento
Se hace un perfilamiento con la herramienta Android Profiler usando Analyze Memory Heap Dump, Track Memory Consumption y find CPU hotspots

<img width="866" alt="Untitled" src="https://github.com/user-attachments/assets/29ccc830-dd8d-4251-85ef-d5aa2e527572">

### Analyze memory heap dump:
<img width="1069" alt="image" src="https://github.com/user-attachments/assets/cf703721-4ea7-42f0-9aa9-2d0c212d13e4">

Se analizó la pantalla de lista de albums. Se puede evidenciar que las clases que más tomaron espacio de memoria fueron MainActivity y CollectionActivity aunque no se presentó un consumo excesivo de memoria. Ninguna clase tomó más del 20% de la memoria.

### Track Memory Consumption:
<img width="1080" alt="image" src="https://github.com/user-attachments/assets/b68f7d05-43ce-44fa-8e90-0929895424a9">


Para este análisis, se tomó el siguiente flujo dentro de la aplicación:
1. Desde el inicio, dar clic en visitante
2. Esperar que carge e ir a lista de albumes

No se aprecian problemas de uso de memoria ya que No hay clases que tomen más del 10% de la memoria durante el flujo descrito.

### Find CPU Hotspots
<img width="1726" alt="image" src="https://github.com/user-attachments/assets/91b8a3e8-972e-48fb-935f-e177baeaf803">


Para este analisis, se tomó el siguiente flujo dentro de la aplicación:
1. Desde el inicio, dar clic en visitante
2. Esperar que cargue e ir a lista de albumes

En este análisis no se aprecia ninguna latencia en el flujo descrito. 


## Issues Encontrados y Corregidos


