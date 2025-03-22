# Issues Activos - Servicio Core

## #81: Ajustes en la Configuración CORS
**Creado:** 2025-03-22T19:11:46+00:00

**Labels:** enhancement

# Ajustes en la Configuración CORS

## Descripción
Se necesitan ajustes en la configuración CORS para permitir el acceso desde el servicio core y mejorar la configuración general de CORS en el controlador RubroListaPrecio.

## Cambios Necesarios

### WebConfig.java
- Agregar `http://core-service:8652` a los orígenes permitidos
- Eliminar comentario redundante de `.allowedOrigins("*")`

### RubroListaPrecioController.java
- Agregar anotación `@CrossOrigin(origins = "*")` para permitir acceso desde cualquier origen

## Motivación
Estos cambios son necesarios para:
1. Permitir comunicación directa con el core-service
2. Mantener consistencia en la configuración CORS
3. Asegurar que el controlador RubroListaPrecio sea accesible desde otros servicios

## Impacto
- No hay breaking changes
- No requiere cambios en base de datos
- No afecta a otros servicios

## Testing
- Verificar que las peticiones desde core-service:8652 funcionen correctamente
- Validar que el controlador RubroListaPrecio sea accesible
- Comprobar que las configuraciones CORS existentes sigan funcionando

## Documentación
- Actualizar la documentación de configuración CORS si existe

---

