## Diagrama de contexto: 
![image](https://github.com/user-attachments/assets/6b5eea84-5296-45c5-a765-89a39bbbf1af)

## Diagrama de arquitectura: Modelo Vista VistaModelo-Repositorio-Adaptador de Servicio y room-Dao
En el diagrama podemos observar los siguientes elementos arquitectónicos:
* Modelo Vista VistaModelo: Del tipo de estilo por capas se utiliza un estilo Modelo Vista VistaModelo. 
  El modelo se comunica con la Vista y la Vista con el Modelo, logrando independencia entre las capa
* Repositorio: Se utiliza un repositorio que implementa un patrón de diseño fachada, para ofrecer servicios sin que las demás capas tengan el detalle de como se implementan. El repositorio usara Adaptador de Servicio para consultas al Api o persistencia local con Dao
* Adaptador de Servicio: Se utiliza un adaptador de servicio con la comunicación con el backend. Este adaptador implementa un patrón de diseño Singletón para que solo haya una entidad de comunicación por cada modelo.
* Dao: Realizará persistencia de objetos en cache local mediante room
![image](https://github.com/user-attachments/assets/5b7d7d5a-072c-4da2-9e15-4e52951de088)
![image](https://github.com/user-attachments/assets/a8f4db69-3764-4f51-aff1-069c90b61142)
   * Nota: Por simplicidad del modelo se muestran únicamente todo el detalle de las clases relacionadas con Álbum en las tres capas, estas serían las mismas clases y relaciones para el detalle de Artista y Colleccionsta



## Diagrama de paquetes:
![image](https://github.com/user-attachments/assets/0a018e9f-bb49-4cf4-9af1-d5c7282e269e)
![image](https://github.com/user-attachments/assets/a2e8f48e-5de7-46eb-9042-da42aeeecdee)




## Modelo de dominio:
![image](https://github.com/user-attachments/assets/3eb309fe-786e-46f7-b743-8b73dca0cbd3)