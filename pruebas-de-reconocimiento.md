# Prueba de Reconocimiento HU04 | Consultar la información detallada de un artista
-- | --
[HU04](https://github.com/jcastanorios/MobileSoftEngineering/wiki/HU04)	Consultar la información detallada de un artista

En esta sección se presenta el informe detallado de una **Prueba Monkey** realizada sobre la aplicación **Vinylsmobile**. El objetivo de esta prueba es evaluar la estabilidad y el rendimiento de la aplicación mediante la simulación de interacciones aleatorias del usuario, como toques en la pantalla, gestos y cambios de actividad.

---

## Paso 1: **Parámetros de la Prueba**

| **Parámetro**             | **Valor**                       | **Descripción**                                                                                                                                                    |
|---------------------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Comando Ejecutado**      | `-p com.vinylsmobile -v 100`    | El comando ejecutado para iniciar el test. `-p` indica el nombre del paquete de la aplicación y `-v 100` indica que el Monkey Test generará 100 eventos.            |
| **Nombre de la Aplicación**| `com.vinylsmobile`              | El nombre del paquete de la aplicación que está siendo probada.                                                                                                  |
| **Número de Eventos**     | `100`                           | El Monkey Test generará un total de **100 eventos aleatorios** durante la ejecución de la prueba.                                                                 |
| **Semilla (Seed)**        | `1732583220022`                 | La semilla aleatoria utilizada para generar la secuencia de eventos. Esto permite reproducir exactamente los mismos eventos si se vuelve a usar esta semilla.           |
| **Actividades Lanzadas**  | `MainActivity, CollectionActivity, PerformerDetailActivity` | Durante la prueba, el Monkey intenta iniciar diferentes actividades dentro de la aplicación, como `MainActivity`, `CollectionActivity` y `PerformerDetailActivity`. |
| **Tipo de Eventos**       | Toques, Gestos, Rotación        | Se inyectan eventos de toques (ACTION_DOWN, ACTION_UP), gestos de rotación y cambios entre actividades en la aplicación.                                           |
| **Error Encontrado**      | `EACCES (Permission Denied)`    | Se encontró un error de permisos al intentar realizar un gesto de **flip**, indicando que el proceso no tiene acceso al dispositivo de entrada (`/dev/input/event0`). |
| **Tiempo de Ejecución**   | `3382 ms`                       | El tiempo total de ejecución de la prueba fue de 3382 ms, durante los cuales el dispositivo no estaba conectado a ninguna red móvil o Wi-Fi.                       |
| **Eventos Inyectados**    | `100`                           | Un total de **100 eventos** fueron inyectados durante la prueba.                                                                                                 |

---

## Paso 2: **Descripción de los Resultados**

### **Comando Ejecutado y Parámetros**
El comando principal ejecutado para la prueba fue:

```bash
-p com.vinylsmobile -v 100
