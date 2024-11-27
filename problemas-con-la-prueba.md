# Informe: issue uso de interfaces no SDK en app

## Se está utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores. Esto puede causar problemas de compatibilidad.

### Interfaces no SDK usadas en tu app:
1. **`MethodHandles$Lookup`**  
   - Relacionado con la reflexión, pero no es parte del SDK público.
   
2. **`CloseGuard`**  
   - Clase interna para detectar recursos no cerrados. No debes usarla.

3. **`DecorView` y `PhoneWindow`**  
   - Clases internas para gestión de ventanas. No son públicas y pueden cambiar sin previo aviso.

- **Alternativa para `CloseGuard`**: Usa `try-with-resources` para manejar recursos.
- **Alternativa para `MethodHandles$Lookup`**: Usa `java.lang.reflect.Method` para reflexión.

### 2. **Reemplazar `DecorView` y `PhoneWindow`**
- Usa clases estándar como `Window`, `View` y `Activity`.

### 3. **Revisar dependencias externas**
- Si una librería usa estas APIs, busca una versión compatible o cambia de librería.

### 4. **Probar en Android 9+**
- Asegúrate de probar tu app en versiones recientes de Android para evitar problemas.

- **Problema**: Usar APIs no públicas puede afectar la estabilidad y compatibilidad.
- **Solución**: Sustituye las APIs no públicas por alternativas dentro del SDK oficial de Android.
