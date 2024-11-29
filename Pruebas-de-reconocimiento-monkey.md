# Prueba de Reconocimiento HU04 - Consultar la Información Detallada de un Artista

**Objetivo de la prueba:** Verificar y validar la estabilidad y el rendimiento de la aplicación a partir de **Monkey Testing**, realizando interacciones aleatorias de acciones de usuario como cambios de actividad y toques en pantalla.

---

## Informe de Ejecución

| **Parámetro**             | **Valor**                       | **Descripción**                                                                                                                                                    |
|---------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Comando Ejecutado**      | `adb shell monkey -p com.vinylsmobile -v 100 -s 1732583220022`    | El comando ejecutado para iniciar la prueba, que genera **100 eventos aleatorios** durante su ejecución.            |
| **Nombre de la Aplicación**| `com.vinylsmobile`              | Nombre del paquete de la aplicación a probar.                                                                                                  |
| **Número de Eventos**     | `100`                           | Durante la ejecución de la prueba, se generaron un total de **100 eventos aleatorios**.                                                                 |
| **Semilla (Seed)**        | `1732583220022`                 | La semilla utilizada para garantizar que los mismos eventos se repitan en futuras ejecuciones.        |
| **Activities Ejecutadas**  | `MainActivity, CollectionActivity, PerformerDetailActivity` | Actividades de la aplicación relacionadas durante la prueba. |
| **Tipo de Eventos**       | Toques, Gestos, Rotación        | Durante la prueba, se inyectaron eventos como toques (ACTION_DOWN, ACTION_UP), gestos de rotación y cambios entre actividades de la aplicación.                                           |
| **Error Encontrado**      | `EACCES (Permission Denied)`    | Se encontró un error de permisos al intentar realizar un gesto de **flip**. Esto indica que el proceso no tenía acceso al dispositivo de entrada (`/dev/input/event0`). |
| **Tiempo de Ejecución**   | `3382 ms`                       | El tiempo total de ejecución de la prueba fue de **3382 ms**, sin conexión a red móvil o Wi-Fi.                       |
| **Dispositivo en el que se realizó la prueba** | `Motorola One Zoom - Android 10` | El dispositivo utilizado para ejecutar la prueba. |
| **Evidencia** |![Evidencia 1](https://github.com/user-attachments/assets/360e56f2-83dd-486d-b131-b2336e10b1f0)|
---
## Replicación de prueba en otro dispositivo

**Objetivo de la prueba:** Replicar la prueba anterior en un segundo dispositivo para verificar el mismo comportamiento del **Monkey Testing**, usando el mismo valor semilla (Seed).

## Diferencias en la Ejecución

| **Parámetro**             | **Valor**                       | **Descripción**                                                                                                                                                    |
|---------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Activities Ejecutadas**  |  | Actividades de la aplicación relacionadas durante la prueba. |
| **Tipo de Eventos**       | Gestos, Toques, Rotación  |  Durante la prueba, se inyectaron eventos como toques (ACTION_DOWN, ACTION_UP), gestos de rotación y cambios entre actividades de la aplicación.    |
| **Error Encontrado**      |  No se encontraron errores |  |
| **Tiempo de Ejecución**   |   |   |
| **Dispositivo en el que se realizó la prueba** | `Galaxy A54 5G - Android 14` | El dispositivo utilizado para ejecutar la prueba. |
| **Evidencia** | 
<img width="1403" alt="image" src="https://github.com/user-attachments/assets/8b8bce05-4c63-444d-80bb-c1047bbe2260">
<img width="1482" alt="image" src="https://github.com/user-attachments/assets/affb6085-10d0-4cae-83bf-508509650517">

 |
