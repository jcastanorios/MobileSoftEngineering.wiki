[MOP-0004] Liberación de referencias de Objetos para Recolección GC y liberación de memoria en ItemAlbumBinding

### Problema:
ViewHolder mantiene una referencia directa a ItemAlbumBinding, lo cual provoca fugas de memoria si las vistas no son recicladas correctamente.

## Ajustes:

### Mocroptimización: Liberación de binding en el ViewHolder
Actualmente, el ViewHolder mantiene una referencia directa a ItemAlbumBinding, lo cual puede provocar fugas de memoria si las vistas no son recicladas correctamente.
Solución:
Se agrega un método unbind en el ViewHolder para liberar los recursos asociados al ViewHolder cuando ha finalizado su cicle :
Evidencias:
![image](https://github.com/user-attachments/assets/e25b1665-fb5a-491c-9ae6-ca392a2d1072)

### Mocroptimización: Liberación de binding en el ViewHolder
Actualmente, Glide utiliza holder.binding.root como contexto. Si el contexto no está asociado al ciclo de vida correcto, puede causar fugas de memoria.
Solución:
Se usa el contexto del ImageView directamente: 
Evidencias:
![image](https://github.com/user-attachments/assets/c285a821-d2a7-4897-a9d7-df849b30f1f5)

### Mocroptimización: Evitar la recreación de Intent en cada clic del Album
Actualmente, Crear un nuevo Intent para cada clic en un álbum puede ser costoso en términos de memoria si se realizan múltiples clics rápidamente.:
Solución:
Se crea una función reutilizable para manejar la navegación:
![image](https://github.com/user-attachments/assets/b16cd196-c22f-4f77-83a5-aecb4527b7a0)




### Issues Corregidos.
[MOP-0003 Uso inadecuado de memoria por objetos de tipo ItemAlbumBinding](https://github.com/users/jcastanorios/projects/2/views/1?pane=issue&itemId=89187620&issue=jcastanorios%7CMobileSoftEngineering%7C135)