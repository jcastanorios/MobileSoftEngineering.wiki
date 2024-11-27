# Informe: Uso de Interfaces No SDK en la App

Problema: Se están utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores, lo que puede generar problemas de compatibilidad en dispositivos más recientes.

### Interfaces No SDK Utilizadas

| **Componente**               | **Descripción**                                                                                                                                 | **Recomendación**                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **CloseGuard**                | Clase interna utilizada para detectar recursos no cerrados. El uso de esta clase no está recomendado.                                            | Usar `try-with-resources` para manejar recursos de manera adecuada y evitar fugas de memoria.          |
| **DecorView y PhoneWindow**   | Clases internas relacionadas con la gestión de ventanas. No son públicas y pueden cambiar sin previo aviso, lo que genera vulnerabilidades.       | Reemplazar el uso de `DecorView` y `PhoneWindow` por clases estándar como `Window`, `View` y `Activity`. |

### Sugerencias
- Realizar pruebas en dispositivos con **Android 9 (Pie)** y versiones posteriores.
- Asegurarse de que el código sea compatible con las versiones más recientes de Android para evitar problemas de compatibilidad en el futuro.

# Informe: Uso de Interfaces No SDK en la App

## Problema: Se están utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores, lo que puede generar problemas de compatibilidad en dispositivos más recientes.

### Interfaces No SDK Utilizadas

| **Componente**               | **Descripción**                                                                                                                                 | **Recomendación**                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **CloseGuard**                | Clase interna utilizada para detectar recursos no cerrados. El uso de esta clase no está recomendado.                                            | Usar `try-with-resources` para manejar recursos de manera adecuada y evitar fugas de memoria.          |
| **DecorView y PhoneWindow**   | Clases internas relacionadas con la gestión de ventanas. No son públicas y pueden cambiar sin previo aviso, lo que genera vulnerabilidades.       | Reemplazar el uso de `DecorView` y `PhoneWindow` por clases estándar como `Window`, `View` y `Activity`. |

### Sugerencias
- Realizar pruebas exhaustivas en dispositivos con **Android 9 (Pie)** y versiones posteriores.
- Asegurarse de que el código sea compatible con las versiones más recientes de Android para evitar problemas de compatibilidad en el futuro.
# Informe: Uso de Interfaces No SDK en la App

## Problema: Se están utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores, lo que puede generar problemas de compatibilidad en dispositivos más recientes.

### Interfaces No SDK Utilizadas

| **Componente**               | **Descripción**                                                                                                                                 | **Recomendación**                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **CloseGuard**                | Clase interna utilizada para detectar recursos no cerrados. El uso de esta clase no está recomendado.                                            | Usar `try-with-resources` para manejar recursos de manera adecuada y evitar fugas de memoria.          |
| **DecorView y PhoneWindow**   | Clases internas relacionadas con la gestión de ventanas. No son públicas y pueden cambiar sin previo aviso, lo que genera vulnerabilidades.       | Reemplazar el uso de `DecorView` y `PhoneWindow` por clases estándar como `Window`, `View` y `Activity`. |

### Sugerencias
- Realizar pruebas exhaustivas en dispositivos con **Android 9 (Pie)** y versiones posteriores.
- Asegurarse de que el código sea compatible con las versiones más recientes de Android para evitar problemas de compatibilidad en el futuro.
# Informe: Uso de Interfaces No SDK en la App

## Problema: Se están utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores, lo que puede generar problemas de compatibilidad en dispositivos más recientes.

### Interfaces No SDK Utilizadas

| **Componente**               | **Descripción**                                                                                                                                 | **Recomendación**                                                                                       |
|------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **CloseGuard**                | Clase interna utilizada para detectar recursos no cerrados. El uso de esta clase no está recomendado.                                            | Usar `try-with-resources` para manejar recursos de manera adecuada y evitar fugas de memoria.          |
| **DecorView y PhoneWindow**   | Clases internas relacionadas con la gestión de ventanas. No son públicas y pueden cambiar sin previo aviso, lo que genera vulnerabilidades.       | Reemplazar el uso de `DecorView` y `PhoneWindow` por clases estándar como `Window`, `View` y `Activity`. |

### Sugerencias
- Realizar pruebas exhaustivas en dispositivos con **Android 9 (Pie)** y versiones posteriores.
- Asegurarse de que el código sea compatible con las versiones más recientes de Android para evitar problemas de compatibilidad en el futuro.
<img width="1150" alt="image" src="https://github.com/user-attachments/assets/7bc82f49-831f-47d3-aa4c-6456aa364a1b">

