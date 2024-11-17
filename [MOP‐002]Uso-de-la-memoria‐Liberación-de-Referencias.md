[MOP-0003] Liberación de referencias de Objetos para Recolección GC y liberación de memoria

### Problema:
Se observa un Retained Size de 6025 bytes para la clase PerformerDetailActivity en el perfil de memoria de Android Studio. Este valor la retención de objetos por referencia, por la actividad podrían persistir más allá de su ciclo de vida normal si no se gestiona adecuadamente.

### Ajuste:
-Revisar el ciclo de vida de la actividad
-Revisar si existen adaptadores o datos de listas que podrían ser optimizados, como liberar arreglos grandes o mapas si ya no son necesarios.
- Eliminar cualquier referencia estática al contexto o a la actividad para evitar que el recolector de basura no pueda liberar la instancia.
- Incorporar una herramienta de monitoreo para detectar si una actividad como PerformerDetailActivity después de suceder el garbage collector.




### Evidencia e Issues Corregidos.
[[MOP-002]Uso de la memoria - consultar la información detallada de un artista](https://github.com/jcastanorios/MobileSoftEngineering/issues/107)