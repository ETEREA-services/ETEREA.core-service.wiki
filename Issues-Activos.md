# Issues Activos - Servicio Core

## #79: Implementación de Control de Comprobantes Faltantes
**Creado:** 2025-03-15T17:19:25+00:00

**Labels:** enhancement, feature

# Implementación de Control de Comprobantes Faltantes

## Descripción
Se implementa un nuevo módulo para detectar y registrar comprobantes faltantes en la secuencia numérica de facturación por fecha.

## Cambios Realizados

### Nuevas Funcionalidades
- Nuevo endpoint `/api/core/consolidado/faltantes/fecha/{fecha}` para procesar comprobantes faltantes
- Nueva entidad `ComprobanteFaltante` para almacenar los comprobantes faltantes
- Implementación del patrón Builder en `ComprobanteFaltante`
- Nuevo repositorio `ComprobanteFaltanteRepository` con operaciones CRUD
- Nuevo servicio `ComprobanteFaltanteService` para la lógica de negocio
- Nuevo servicio facade `ConsolidadoService` para la lógica de procesamiento

### Mejoras
- Refactorización de `VencimientoController` para usar constructor injection
- Nuevos métodos en `ClienteMovimientoRepository` para búsqueda y eliminación
- Optimización de imports y uso de métodos reference en `ClienteMovimientoService`

### Detalles Técnicos
- La detección de faltantes se realiza agrupando por:
  - Letra de comprobante
  - Punto de venta
  - Campo debita del comprobante
- Se utiliza programación funcional (streams) para el procesamiento
- Implementación de logs detallados para debugging
- Manejo transaccional en operaciones críticas

## Testing
- Verificar el endpoint con diferentes fechas
- Validar la detección correcta de faltantes
- Comprobar la persistencia en base de datos
- Verificar el manejo de casos borde (sin faltantes, fechas sin comprobantes)

## Documentación
- Agregar documentación Swagger/OpenAPI para el nuevo endpoint
- Actualizar la wiki con el nuevo proceso de control de comprobantes

## Notas
- Se requiere la base de datos actualizada con la nueva tabla `comprobfaltante`
- El proceso es idempotente y puede ejecutarse múltiples veces para la misma fecha

---

