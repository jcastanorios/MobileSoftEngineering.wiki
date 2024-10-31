
**Repositorios**
|Nombre | Ubicación (url/directorio) | Propósito|
|-- | -- | --|
|MobileSoftEngineering| https://github.com/jcastanorios/MobileSoftEngineering | Gestionar los cambios y avances del código del proyecto del curso, con las tareas relacionadas.

| **Nombre de la Rama** | **Propósito**                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------|
| **main**              | Almacenar la versión funcional más reciente del código del proyecto y versionar los cambios realizados al código. |
| **develop**           | Almacenar la versión en desarrollo del código del proyecto. Desde aquí parten todos los feature para desarrollar nuevas funcionalidades. |
| **Integración**       | El proceso de integración debe hacerse siguiendo la modalidad “squash and merge”.                               |



**Acuerdos**
|Acción | Quién | Cuándo | Dónde|
|-- | -- | -- | --|
|Descargar cambios (pull) desde repositorio remoto. | Integrante del equipo de desarrollo. | Al finalizar el desarrollo de una funcionalidad y antes de integrarla. | Rama master local.|
|Solucionar conflictos. | Integrante del equipo de desarrollo. | Al actualizar los cambios desde repositorio remoto y recibir una notificación de conflicto en el repositorio local. | Rama master local|
|Al realizar una prueba siempre aplicar plataforma de pruebas xUnit 1.preparar datos de entrada 2.evaluar 3.recuperar los resultados y 4.limpiar el ambiente | Integrante grupo| Al implementar una funcionalidad | Rama master remota.|
|Features se activan desde develop | Integrante grupo| Al iniciar la implementación de una nueva funcionalidad | Rama develop remota.|
|El nombre de los features cumple el siguiente formato "feature/<<nombre_historia>>" | Integrante grupo| Al iniciar la implementación de una nueva funcionalidad | Rama develop remota.|
|El commit cumple con un mensaje claro que indica a quien no conoce, el cambio que se ha realizado | Integrante grupo| Al realizar un commit sobre el feature que este trabajando | feature del requerimiento.|
|Antes de cerrar cualquier desarrollo desde un feature hacia develop se debe generar un Pull request con al menos 1 aprobador. El proceso de integración debe hacerse siguiendo la modalidad “squash and merge”| Integrante grupo| Al merge desde el feature hacia develop | feature del requerimiento.|



