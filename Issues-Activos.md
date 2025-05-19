# Issues Activos - Servicio Core

## #91: Implementación del módulo de Posición IVA y mejoras en el sistema de facturación
**Creado:** 2025-05-19T10:07:21+00:00

**Labels:** enhancement

# Implementación del módulo de Posición IVA y mejoras en el sistema de facturación

## Descripción
Se ha implementado un nuevo módulo para la gestión de posiciones IVA y se han realizado mejoras en el sistema de facturación para integrar esta información en el proceso de facturación.

## Cambios Realizados

### Nuevo Módulo de Posición IVA
- Implementado `PosicionIvaController` con endpoint para búsqueda por ID
- Creada entidad `PosicionIva` con mapeo JPA
  - Campos: posicionId, nombre, userId, idPosicionIvaArca
- Implementado `PosicionIvaService` con logging mejorado
- Agregada integración con la entidad `Cliente` mediante relación OneToOne
- Implementado manejo de excepciones específico (`PosicionIvaException`)

### Mejoras en el Sistema de Facturación
- Agregado campo `idCondicionIva` en `FacturacionDto`
- Integrada la posición IVA en el proceso de facturación en `MakeFacturaProgramaDiaService`
- Mejorado el manejo de posiciones IVA en la generación de facturas

### Actualizaciones Técnicas
- Actualizado SpringDoc OpenAPI a versión 2.8.8
- Optimizado código en `ClienteController` para mejor legibilidad
- Mejorado el logging en el proceso de facturación

## Impacto
- Mejora en la gestión de posiciones IVA de clientes
- Mayor precisión en la facturación con respecto a condiciones impositivas
- Mejor trazabilidad mediante logging mejorado

## Pruebas Realizadas
- Verificación del endpoint de búsqueda de posición IVA
- Validación de la integración con el proceso de facturación
- Comprobación del manejo de casos nulos y excepciones

## Notas Adicionales
- Se recomienda actualizar la documentación de la API para incluir los nuevos endpoints
- Verificar la compatibilidad con sistemas externos que consuman la información de facturación
- Considerar la migración de datos existentes para la nueva estructura de posición IVA

## Dependencias
- Spring Boot 3.4.5
- SpringDoc OpenAPI 2.8.8
- MySQL Connector 9.3.0
- ModelMapper 3.2.3

---

