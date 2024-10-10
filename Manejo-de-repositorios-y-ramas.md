
**Repositorios**
|Nombre | Ubicación (url/directorio) | Propósito|
|-- | -- | --|
|MISW4201-202414-FrontEnd-Grupo18 | https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202414-Frontend-Grupo18 | Gestionar los cambios y avances del código del proyecto del curso, con las tareas relacionadas al front.
|MISW4201-202414-Backend-Grupo18 | https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202414-Backend-Grupo18/wiki| Gestionar los cambios y avances del código del proyecto del curso, con las tareas relacionadas con el backend.
Repositorio local de desarrollo |https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202414-Backend-Grupo18|Gestionar los cambios y avances del código que se hagan localmente|


**Ramas**
|Nombre rama | Propósito|
|-- | --|
|main | Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código.|
|develop| Almacenar versión en desarrollo del código del proyecto.  Desde aquí parten todos los feature para desarrollar nuevas funcionalidades|



**Acuerdos**
|Acción | Quién | Cuándo | Dónde|
|-- | -- | -- | --|
|Descargar cambios (pull) desde repositorio remoto. | Integrante del equipo de desarrollo. | Al finalizar el desarrollo de una funcionalidad y antes de integrarla. | Rama master local.|
|Solucionar conflictos. | Integrante del equipo de desarrollo. | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local. | Rama master local|
|Al realizar una prueba siempre aplicar plataforma de pruebas xUnit 1.preparar datos de entrada 2.evaluar 3.recuperar los resultados y 4.limpiar el ambiente | Integrante grupo 18| Al implementar una funcionalidad | Rama master remota.|
|Features se activan desde develop | Integrante grupo 18| Al iniciar la implementación de una nueva funcionalidad | Rama develop remota.|
|El nombre de los features cumple el siguiente formato "feature/<<nombre_historia>>" | Integrante grupo 18| Al iniciar la implementación de una nueva funcionalidad | Rama develop remota.|
|El commit cumple con un mensaje claro que indica a quien no conoce, el cambio que se ha realizado | Integrante grupo 18| Al realizar un commit sobre el feature que este trabajando | feature del requerimiento.|
|Antes de cerrar cualquier desarrollo desde un feature hacia develop se debe generar un Pull request con al menos 1 aprobador| Integrante grupo 18| Al merge desde el feature hacia develop | feature del requerimiento.|

