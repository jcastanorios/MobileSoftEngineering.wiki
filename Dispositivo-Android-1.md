## Tipo de Dispositivo
Samsung Galaxy A50: Pantalla Super AMOLED de 6.4” con resolución FHD+ y tasa de refresco de 60 Hz. Procesador Exynos 7 Octa 9610 (10 nm) acompañado de 4 GB de RAM y almacenamiento interno de 64 GB, expandible mediante microSD. Configuración de cámara trasera triple: principal de 25 MP, ultra gran angular de 8 MP y sensor de profundidad de 5 MP. Cámara frontal de 25 MP. Batería de 4000 mAh con carga rápida de 15W. Corre Android 11, con conectividad Wi-Fi, Bluetooth 5.0, FM Radio, NFC y sensor de huellas dactilares bajo pantalla.

## Perfilamiento
Se hace un perfilamiento con la herramienta Android Profiler usando Analyze Memory Heap Dump, Track Memory Consumption y find CPU hotspots
<img width="866" alt="Untitled" src="https://github.com/user-attachments/assets/29ccc830-dd8d-4251-85ef-d5aa2e527572">

### Analyze memory heap dump:
<img width="1070" alt="image" src="https://github.com/user-attachments/assets/e8606215-394a-41d5-99de-fb9fd1642d49">
Se analizó la pantalla de lista de albums. Se puede evidenciar que las clases que más tomaron espacio de memoria fueron MainActivity y CollectionActivity aunque no se presentó un consumo excesivo de memoria. Ninguna clase tomó más del 20% de la memoria.

### Track Memory Consumption:
<img width="909" alt="image" src="https://github.com/user-attachments/assets/cb663021-7a4a-4e9b-92ed-e01ae07a4aaf">

Para este análisis, se tomó el siguiente flujo dentro de la aplicación:
1. Desde el inicio, dar clic en visitante
2. Esperar que carge e ir a lista de albumes

No se aprecian problemas de uso de memoria ya que No hay clases que tomen más del 10% de la memoria durante el flujo descrito.

### Find CPU Hotspots
<img width="1623" alt="image" src="https://github.com/user-attachments/assets/a215be0a-e3ab-41d7-8d10-51cd6be3678d">

Para este analisis, se tomó el siguiente flujo dentro de la aplicación:
1. Desde el inicio, dar clic en visitante
2. Esperar que cargue e ir a lista de albumes

En este análisis no se aprecia ninguna latencia en el flujo descrito. 


## Issues Encontrados y Corregidos


