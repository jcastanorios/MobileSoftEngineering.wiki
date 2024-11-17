## Datos Generales
- **Nombre del proyecto o tema**: Mobile Soft - Vinilos
- **Fecha**: 12 de noviembre 2024
- **Hora**: 9:00pm a 10:30pm
- **Lugar**: [Virtual-Huddle]
- **Tipo de reunión**: [Ordinaria]

---

## Participantes
Nombre | Correo Electrónico 
-- | -- 
Santiago Alvarez | s.alvarez112@uniandes.edu.co 
Juan Gonzalo Castaño R | j.castanor@uniandes.edu.co 
María Camila Martínez | mc.martinezm12@uniandes.edu.co 
Orlando Giovanny Solarte Delgado | o.solarte@uniandes.edu.co 

---

## Orden del día
1. Revisión de avances de la iteración 2 (Semana 2).
2. Definición de acciones para optimización de desempeño.
3. Asignación de compromisos.
4. Próxima reunión.

---

## Desarrollo de la reunión

### 1. Revisión de avances de la iteración 2 (Semana 2)
El equipo revisa los avances en las tareas asignadas y discute los siguientes puntos destacados:

- **Issue Performer**:
  - Modificar la interfaz para agregar el tipo de artista (banda o músico).
  - Ajustar el detalle de artista para invocar el método correcto según el tipo de artista.
- **Refactorización de `AlbumFragment`**:
  - Cambiar el nombre a `CollectionFragment`.
  - Crear un nuevo adaptador derivado de `AlbumAdapter` para manejar cambios específicos.

### 2. Definición de acciones para optimización de desempeño
Se establecen las siguientes prioridades para mejorar el rendimiento de la aplicación:

- **Cache**:
  - Implementar caching en imágenes utilizando Glide o Room.
- **Corutinas**:
  - Optimizar llamadas suspend en el API REST para evitar bloqueos.
- **Memoria**:
  - Documentar las estrategias de manejo de memoria en la Wiki del proyecto.
- **Microoptimizaciones**:
  - Etiquetar issues relacionados con optimización para facilitar el rastreo y documentación.

### 3. Asignación de compromisos
3.1 Actualización del diseño arquitectónico:
   - **Orlando**: Documentar y actualizar las estrategias de cache y optimización en la Wiki.

3.2 Pruebas E2E:
   - **HU05 - Consultar Listado de Coleccionistas**: Juan.
   - **HU03 - Consultar Listado de Artistas**: Camila.
   - **HU04 - Consultar Información detallada de un artista**: Santiago.

3.3 Microoptimizaciones:
   - Etiquetar issues existentes y documentar en el repositorio: **Juan**.
   - Realizar análisis de perfilamiento y ajustes de memoria: **Camila y Orlando**.

3.4 Ejecución de pruebas:
   - **Santiago**: Preparar APK de entrega y ejecutar pruebas finales.
   - **Orlando**: Consolidar reporte de resultados de pruebas Monkey y perfilamiento.

### 4. Próxima reunión
Se programa una reunión para el jueves 16 de noviembre a las 8:00pm de manera virtual. Los objetivos serán:
- Revisión del progreso en optimización de desempeño.
- Verificación de las pruebas realizadas.
- Planeación de la entrega final de la iteración 2.

---

## Anexos
![Mapa Mental de la Reunión](https://github.com/user-attachments/assets/your-uploaded-image-link)
