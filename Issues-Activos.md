# Issues Activos - Servicio Core

## #77: Refactorizar sistema de cotizaciones para soportar conversión entre monedas
**Creado:** 2025-03-03T22:46:04+00:00

**Milestone:** Módulo Contable

**Labels:** enhancement, feature

# Refactorizar sistema de cotizaciones para soportar conversión entre monedas

## Descripción
Se necesita reestructurar el sistema de cotizaciones para permitir la conversión directa entre cualquier par de monedas, no solo desde/hacia ARS. Esto incluye cambios en el modelo de datos, endpoints y lógica de negocio.

## Objetivos
1. Permitir cotizaciones entre cualquier par de monedas
2. Mantener histórico de cotizaciones origen/destino
3. Calcular coeficientes de conversión automáticamente
4. Optimizar queries y performance

## Cambios Técnicos

### Modelo de Datos
- Modificar MonedaCotizacion:
  - Agregar monedaIdOrigen y monedaIdDestino
  - Separar cotizaciones origen/destino
  - Agregar campo coeficiente
  - Actualizar constraints únicos

### Endpoints
- Actualizar rutas para soportar pares de monedas:
  - `/periodo/{monedaIdOrigen}/{monedaIdDestino}/{fechaDesde}/{fechaHasta}`
  - `/fill/{monedaIdOrigen}/{monedaIdDestino}/{fechaDesde}/{fechaHasta}`
  - `/cotizacion/generate/{monedaIdOrigen}/{monedaIdDestino}/{fechaDesde}/{fechaHasta}`

### Servicios
- Refactorizar MonedaCotizacionService:
  - Separar lógica de cotizaciones
  - Implementar cálculo de coeficientes
  - Mejorar manejo de errores
  - Optimizar consultas a API externa

### Repositorios
- Actualizar queries SQL:
  - Adaptar joins para nuevas columnas
  - Optimizar cálculos con coeficientes
  - Actualizar índices

## Criterios de Aceptación
1. Conversión funciona entre cualquier par de monedas
2. Performance similar o mejor al sistema actual
3. Tests unitarios actualizados y pasando
4. Documentación actualizada
5. No hay pérdida de datos históricos

## Etiquetas
- breaking-change
- enhancement
- refactor

---

