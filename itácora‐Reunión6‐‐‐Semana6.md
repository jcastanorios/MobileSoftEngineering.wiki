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
![image](https://github.com/user-attachments/assets/f3957d1f-ac01-490f-b971-ecde4a265cd0)

## Desarrollo de la reunión

### 1. Revisión de avances de la iteración 2 (Semana 2)
El equipo revisa los avances en las tareas asignadas y discute los siguientes puntos destacados:

- **Issue Performer**:
  - Modificar la interfaz para agregar el tipo de artista (banda o músico).
  - Ajustar el detalle de artista para invocar el método correcto según el tipo de artista.
- **Refactorización de `AlbumFragment`**:
  - Cambiar el nombre a `CollectionFragment`.
  - Crear un nuevo adaptador derivado de `AlbumAdapter` para manejar cambios específicos.
  - Cargar solo los dos primeros elementos y el botón ver más encollectión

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
   - Documentar y actualizar las estrategias de cache y optimización en la Wiki del documento de arquitectura. Orlando

3.2 Pruebas E2E:
   - **HU05 - Consultar Listado de Coleccionistas**: Juan.
   - **HU03 - Consultar Listado de Artistas**: Camila.
   - **HU04 - Consultar Información detallada de un artista**: Santiago.

3.3 Microoptimizaciones:
   - Perfilamiento. Se ejecutarán en tres dispositivos Android(Juan, Santiago y Orlando) y se reportarán los bugs como issues.
        - Definir la plantilla de los issues: **Juan**.````
   - Realizar microoptimizaciones encontradas: Todos
   - Implementar Cache Room + Dao: Orlando
   - Documentar el uso de Glide cache para el manejo de imágenes. Orlando
   - Documentar el uso de las rutinas para evitar ANRs. Orlando
   - Micro Optimizaciones de Lint: Camila
         
3.4 Resultados de pruebas: Santiago
    - Documentar los resultados de la estrategia de pruebas

3.4 Realizar entrega: Santiago
   - Preparar APK.
   - Realizar Release
   - Realizar la entrega iteración 2

### 4. Próxima reunión
Se programa una reunión para el jueves 14 de noviembre a las 8:00pm de manera virtual. Los objetivos serán:
- Revisión del progreso en optimización de desempeño.
- Realizar un ejercicio de perfilamiento en equipo.
- Planeación de la entrega final de la iteración 2.

---


