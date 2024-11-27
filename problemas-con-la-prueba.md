# Informe: issue uso de interfaces no SDK en app

## Se está utilizando **APIs no públicas** que no son compatibles con Android 9 (Pie) y versiones posteriores. Esto puede causar problemas de compatibilidad.

### Interfaces no SDK usadas:

|--------|----------|-----------|
|CloseGuard        | Clase interna para detectar recursos no cerrados. No se debe usar|Alternativa para CloseGuard usar try-with-resources para manejar recursos.|
|DecorView y PhoneWindow|Clases internas para gestión de ventanas. No son públicas y pueden cambiar sin previo aviso.|Reemplazar DecorView y PhoneWindow usar clases estándar como Window, View y Activity.|

Sugerencias: Probar en Android 9 asegurarse de probar en versiones mas recientes de Android para evitar problemas.