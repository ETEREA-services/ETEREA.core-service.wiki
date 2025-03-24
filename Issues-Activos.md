# Issues Activos - Servicio Core

## #85: Optimización del control de comprobantes faltantes y mejoras en el mapeo JPA
**Creado:** 2025-03-24T23:24:13+00:00

**Labels:** enhancement

## Descripción
Se requiere optimizar el control de comprobantes faltantes y mejorar el mapeo JPA de las entidades, además de refinar la búsqueda de comprobantes por punto de venta.

## Cambios Requeridos

### 1. Mejoras en ComprobanteFaltante
- Agregar anotaciones JPA para mapeo correcto de relaciones:
  - `@JoinColumn(name = "cfa_neg_id", insertable = false, updatable = false)` para negocio
  - `@JoinColumn(name = "cfa_cmp_id", insertable = false, updatable = false)` para comprobante
- Eliminar inicialización redundante de `comprobanteFaltanteId` en el Builder

### 2. Optimización de Búsqueda de Comprobantes
- Modificar método en `ClienteMovimientoRepository`:
  - Renombrar a `findAllByFechaComprobanteAndPuntoVentaGreaterThanAndComprobanteLibroIva`
  - Agregar filtro por punto de venta mayor que cero
- Actualizar `ClienteMovimientoService` para usar el nuevo método

### 3. Mejoras en ConsolidadoService
- Expandir la clave de agrupación para incluir `comprobanteAfipId`
- Optimizar el logging de grupos:
  - Mostrar solo información relevante (mínimo y máximo número de comprobante)
  - Mejorar legibilidad del log
  - Implementar manejo de nulos

## Impacto
- No hay cambios en la estructura de la base de datos
- Mejora en la precisión del control de comprobantes faltantes
- Optimización en el rendimiento de las consultas
- Mejor legibilidad en los logs

## Pruebas Requeridas
1. Verificar que las relaciones JPA funcionen correctamente
2. Validar que la búsqueda de comprobantes excluya puntos de venta = 0
3. Comprobar que la agrupación de comprobantes sea correcta
4. Verificar que los logs muestren la información resumida correctamente

## Documentación
- Actualizar documentación de la API si es necesario
- Documentar el nuevo formato de logs
- Actualizar diagramas de relaciones si existen

## Consideraciones Técnicas
- Asegurar que el manejo de nulos sea robusto
- Verificar que las consultas JPA sean eficientes
- Mantener la compatibilidad con el código existente

---

