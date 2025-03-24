# Issues Activos - Servicio Core

## #83: Refactorización del proceso de facturación y actualización de dependencias
**Creado:** 2025-03-24T15:43:07+00:00

**Labels:** enhancement

## Descripción
Se requiere realizar una refactorización del proceso de facturación para mejorar la organización del código y actualizar las dependencias del proyecto.

## Cambios Requeridos

### 1. Actualización de Dependencias
- Actualizar Spring Boot a versión 3.4.4
- Actualizar Kotlin a versión 2.1.20
- Actualizar Spring Cloud a versión 2024.0.1
- Actualizar SpringDoc OpenAPI a versión 2.8.6
- Eliminar versión explícita de Caffeine (usar la versión del parent)

### 2. Refactorización del Proceso de Facturación
- Crear nuevo controlador `FacturacionController` para manejar operaciones de facturación
- Crear nuevo DTO `DatoUnaFacturaDto` para transferencia de datos
- Eliminar `VentaDto` obsoleto
- Crear nuevos servicios:
  - `FacturacionService`: Maneja la lógica principal de facturación
  - `ContabilidadService`: Maneja la lógica contable

### 3. Mejoras en el Código
- Refactorizar `MakeFacturaProgramaDiaService`:
  - Eliminar código duplicado
  - Mejorar manejo de nulos
  - Agregar logging mejorado
  - Separar responsabilidades en servicios específicos

### 4. Configuración CORS
- Actualizar configuración CORS en `WebConfig.java`
- Eliminar origen redundante `http://core-service:8652`

## Impacto
- No hay cambios en la base de datos
- No hay cambios en la API pública
- Mejora en la organización del código y separación de responsabilidades

## Pruebas Requeridas
1. Verificar que todas las dependencias actualizadas funcionen correctamente
2. Probar el proceso de facturación completo
3. Verificar que los logs muestren la información correcta
4. Validar que la configuración CORS siga funcionando como se espera

## Documentación
- Actualizar la documentación de la API si es necesario
- Documentar los nuevos servicios y sus responsabilidades

## Consideraciones Técnicas
- Mantener la compatibilidad con el sistema existente
- Asegurar que los logs sean útiles para debugging
- Mantener las transacciones atómicas

---

