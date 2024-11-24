# Prueba de Reconocimiento HU04 Consultar la información detallada de un artista

**Objetivo de la prueba:** verificar y validar la estabilidad y el rendimiento de la aplciación a partir de monkey testing realizando interacciones aleatorias de acciones de usuario como cambios de actividad y toques en pantalla.
---

##**Informe de ejecución**

| **Parámetro**             | **Valor**                       | **Descripción**                                                                                                                                                    |
|---------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Comando Ejecutado**      | `-p com.vinylsmobile -v 100`    |            |
| **Nombre de la Aplicación**| `com.vinylsmobile`              | Nombre del paquete de la aplicación a probar.                                                                                                  |
| **Número de Eventos**     | `100`                           | Número de eventos **100 eventos aleatorios** durante la ejecución de la prueba.                                                                 |
| **Semilla (Seed)**        | `1732583220022`                 | semilla para volver a repetir los mismos pasos de la prueba        |
| **Activities Ejecutadas**  | `MainActivity, CollectionActivity, PerformerDetailActivity` | |
| **Tipo de Eventos**       | Toques, Gestos, Rotación        | Se inyectan eventos de toques (ACTION_DOWN, ACTION_UP), gestos de rotación y cambios entre actividades en la aplicación.                                           |
| **Error Encontrado**      | `EACCES (Permission Denied)`    | Se encontró un error de permisos al intentar realizar un gesto de **flip**, indicando que el proceso no tiene acceso al dispositivo de entrada (`/dev/input/event0`). Events injected: 100 :Sending rotation degree=0, persist=false :Dropped: keys=0 pointers=0 trackballs=0 flips=2 rotations=0|
| **Tiempo de Ejecución**   | `3382 ms`                       | Tiempo total de ejecución de la prueba 3382 ms, no existe conexión a red móvil o Wi-Fi.                       |
| **Dispositivo en el que se realizó la prueba**|Motorola One Zoom - Android 10||
|Evidencias|<img width="414" alt="image" src="https://github.com/user-attachments/assets/360e56f2-83dd-486d-b131-b2336e10b1f0">|


