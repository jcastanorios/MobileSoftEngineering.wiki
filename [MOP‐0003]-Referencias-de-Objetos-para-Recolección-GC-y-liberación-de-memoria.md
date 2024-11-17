[MOP-0003] Liberación de referencias de Objetos para Recolección GC y liberación de memoria

### Problema:
Los objetos de clase tipo Álbum no se están liberando adecuadamente para ser limpiados por el garbage collector. Lo cual causa crecimiento de memoria. Se identifica que en cada actualización de los datos de Album se crea una nueva instancia de AlbumAdapter. Esto reemplaza adaptador existente y puede causar retención innecesaria a los datos anteriores No se limpia el Adaptador en onDestroyView

### Ajuste:
- Se usa una instancia persistente del adaptador y actualizar dinámicamente los datos de los álbum, cuando hayan cambios. De esta manera no se vuelven a crear un adaptador por cada llamado y generando múltimples instancias de Album
- También se limpia adecuadamente el adaptador del fragmento, para que el Garbage Collector realice liberación de memoria.

### Evidencias:
![image](https://github.com/user-attachments/assets/f1bb4cee-a0e1-493d-923f-4f33a3c8e3c8)
![image](https://github.com/user-attachments/assets/d0d25748-4205-4fed-a666-825ba3eecda8)

Como ejemplo se realiza perfilamiento y se liberan 8 objetos de tipo álbum
![image](https://github.com/user-attachments/assets/1e9c71a8-8d2c-4a4d-bb64-96bb3a70c191)








### Issues Corregidos.
[MOP-0003 Uso inadecuado de memoria por objetos de tipo Album](https://github.com/jcastanorios/MobileSoftEngineering/issues/110)