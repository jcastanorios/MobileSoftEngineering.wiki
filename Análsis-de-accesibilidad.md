# **Informe de Ajustes de Accesibilidad**

## **Introducción**
Este documento presenta los resultados y ajustes realizados tras analizar la accesibilidad de la aplicación mediante herramientas automáticas y revisión manual. El análisis se llevó a cabo utilizando el scanner de accesibilidad de Android y herramientas complementarias como **Firebase Robo**. Adicionalmente, se incluyeron observaciones obtenidas de las recomendaciones de Lint para mejorar la accesibilidad y la calidad del código.

## **Resultados del Análisis de Accesibilidad**

### **Tipos de Problemas Detectados**

| **Tipo de Problema**       | **Descripción**                                                                                                     |
|----------------------------|---------------------------------------------------------------------------------------------------------------------|
| **Advertencias**            | Problemas importantes que impactan la accesibilidad y requieren atención prioritaria, pero no son bloqueantes.      |
| **Problemas Menores**       | Inconvenientes que afectan la experiencia del usuario, pero no de forma crítica.                                   |
| **Sugerencias**             | Mejora opcional para optimizar la accesibilidad general.                                                           |


### **Categorías Principales**

| **Categoría**                    | **Hallazgos**                                                                                                                |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| **Tamaño de Objetivos Táctiles** | Algunos elementos táctiles no cumplen con el tamaño mínimo recomendado (48dp) para una interacción cómoda y accesible.        |
| **Contraste Bajo**               | Se identificaron elementos con un contraste insuficiente entre el texto y el fondo, dificultando la lectura para usuarios con baja visión. |
| **Etiquetas de Contenido**       | Faltan etiquetas descriptivas o son duplicadas, lo que afecta a los lectores de pantalla y la navegación.                     |
| **Recomendaciones de Lint**      | Problemas relacionados con la semántica de las vistas y la implementación técnica de la interfaz.                            |

## Informe gráfico de accesibilidad prueba Robo Firebase
<img width="1130" alt="image" src="https://github.com/user-attachments/assets/8bfefa79-dce4-4991-87b7-d2c8c5299868">
<img width="1124" alt="image" src="https://github.com/user-attachments/assets/37dbd841-23ac-463b-b6ce-135b760d2a71">
<img width="1124" alt="image" src="https://github.com/user-attachments/assets/f3a921e7-9715-4a33-b14d-2ec359772567">
<img width="1117" alt="image" src="https://github.com/user-attachments/assets/29ecaef5-23f8-4455-b466-7e94e3cdc82e">
<img width="1117" alt="image" src="https://github.com/user-attachments/assets/d124ca96-4595-4ad2-8659-39dac7f0e039">
<img width="1117" alt="image" src="https://github.com/user-attachments/assets/04c5c47c-e1ce-4eed-bdfd-e7ab6a1fbb3d">


## **Ajustes Realizados**

Todos los ajustes realizados gracias a las recomendaciones de los scanner de accesibilidad fueron implementados en la aplicación. Puede encontrarse el detalle en este [Pull Request](https://github.com/jcastanorios/MobileSoftEngineering/pull/134).

### **1. Tamaño de Objetivos Táctiles**
**Problema Detectado:**  
Elementos como botones y áreas táctiles tenían un tamaño menor a los 48dp recomendados, lo que dificultaba la interacción en pantallas táctiles.

**Acciones Realizadas:**
- **Actualización de Tamaño:** Se modificó el tamaño mínimo de los botones y áreas táctiles afectadas. Se ajustaron los valores en `layout_width` y `layout_height` a un mínimo de **48dp**:
    ```xml
    <Button
        android:layout_width="48dp"
        android:layout_height="48dp"
        android:text="@string/label_button"
        ... />
    ```
- **Espaciado en ViewGroups:** Para botones contenidos dentro de `LinearLayout` o `ConstraintLayout`, se ajustaron los `LayoutParams` para asegurar el cumplimiento del tamaño táctil mínimo, considerando padding y márgenes.


### **2. Contraste Bajo**
**Problema Detectado:**  
Se identificaron colores con bajo contraste entre el fondo y el texto, que no cumplían con el estándar WCAG (nivel AA, ratio mínimo 4.5:1).

**Acciones Realizadas:**
- Se corrigieron los colores problemáticos siguiendo la recomendación de contraste de accesibilidad:
    - Fondo Naranja: Se cambió el color de fondo a **#D14900** para cumplir con el ratio de contraste cuando el texto es blanco.
    - Fondo Azul: Se utilizó **#1C578A** para garantizar la visibilidad del texto blanco.
    ```xml
    <Button
        android:backgroundTint="#D14900"
        android:textColor="@android:color/white"
        ... />
    ```

### **3. Etiquetas de Contenido**
**Problema Detectado:**  
Faltaban etiquetas en algunos elementos, o varias vistas compartían descripciones idénticas, lo que podía generar confusión para los lectores de pantalla.

**Acciones Realizadas:**
- Se añadieron etiquetas descriptivas claras con el atributo `android:contentDescription` para elementos interactivos:
    ```xml
    <ImageView
        android:contentDescription="@string/desc_profile_picture"
        ... />
    ```
- Se utilizaron descripciones únicas para vistas similares.
- En casos donde las descripciones eran gestionadas por la API y no se podían modificar localmente, se documentó la limitación como un aspecto conocido.


### **4. Recomendaciones de Lint**
**Problemas Detectados:**  
Lint generó recomendaciones adicionales relacionadas con:
- Semántica de vistas.
- Uso de elementos obsoletos.
- Optimización de layouts.

**Acciones Realizadas:**
- Se siguieron las recomendaciones proporcionadas en el [Issue #117 del repositorio](https://github.com/jcastanorios/MobileSoftEngineering/issues/117), corrigiendo problemas técnicos y mejorando la accesibilidad.


## **Limitaciones**

### **Elementos Controlados por la API**
Algunos ajustes relacionados con etiquetas de contenido no pudieron realizarse debido a que las descripciones son gestionadas directamente por la API del backend. Aunque estas limitaciones están fuera de nuestro alcance, se realiza el reporte de dicha mejora.


## **Conclusión**
El análisis y los ajustes realizados mejoraron significativamente la accesibilidad de la aplicación en las áreas de interacción táctil, contraste y etiquetas de contenido. Aunque persisten algunas limitaciones externas, la aplicación cumple con los estándares de accesibilidad nivel AA en la mayoría de las áreas evaluadas.

