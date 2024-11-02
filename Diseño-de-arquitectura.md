## Diagrama de contexto: 
![image](https://github.com/user-attachments/assets/6b5eea84-5296-45c5-a765-89a39bbbf1af)

## Diagrama de arquitectura: Modelo Vista VistaModelo-Repositorio-Adaptador de Servicio
En el diagrama podemos observar los siguientes elementos arquitectónicos:
* Modelo Vista VistoModelo: Del tipo de estilo por capas se utiliza un estilo Modelo Vista VistaModelo. 
  El modelo se comunica con la Vista y la Vista con el Modelo, logrando independencia entre las capa
* Repositorio: Se utiliza un repositorio que implementa un patrón de diseño fachada, para ofrecer servicios sin que las demás capas tengan el detalle de como se implementan.
* Adaptador de Servicio: Se utiliza un adaptador de servicio con la comunicación con el backend. Este adaptador implementa un patrón de diseño Singletón para que solo haya una entidad de comunicación por cada modelo.
![image](https://github.com/user-attachments/assets/5b7d7d5a-072c-4da2-9e15-4e52951de088)
![image](https://github.com/user-attachments/assets/fe825c41-0beb-4653-a308-3256ad0068e5)



## Modelo de datos:
<img width="453" alt="image" src="https://github.com/user-attachments/assets/59a02d7f-4b19-4511-8c58-7d8b4992d8c2">
