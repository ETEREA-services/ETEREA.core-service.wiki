# Issues Activos - Servicio Core

## #87: Actualización de Documentación y Mejoras en el Servicio Core
**Creado:** 2025-05-01T10:16:04+00:00

**Milestone:** Módulo Ventas

**Labels:** documentation, enhancement

# Actualización de Documentación y Mejoras en el Servicio Core

## Descripción
Se han realizado varias mejoras y actualizaciones en el servicio core, incluyendo actualización de documentación, optimización de la pipeline y mejoras en el manejo de conceptos facturados.

## Cambios Realizados

### Documentación
- [x] Actualización del README.md con nuevas badges y secciones
- [x] Creación del archivo CHANGELOG.md siguiendo el formato Keep a Changelog
- [x] Adición de sección de Docker en la documentación
- [x] Actualización de las versiones de dependencias en la documentación

### Pipeline
- [x] Optimización del comando Maven en el workflow de GitHub Actions
  - Cambio de `mvn clean verify install -DskipTests` a `mvn -B verify -DskipTests`

### Mejoras en el Código
- [x] Optimización del repositorio ConceptoFacturado
  - Cambio de `findByArticuloMovimientoId` a `findTopByArticuloMovimientoId`
  - Mejora en el manejo de nulos usando `Objects.requireNonNull`

## Detalles Técnicos

### Versiones Actualizadas
- Kotlin: 2.1.10 → 2.1.20
- Spring Boot: 3.4.3 → 3.4.4
- Spring Cloud: 2024.0.0 → 2024.0.1
- SpringDoc OpenAPI: 2.8.5 → 2.8.6

### Nuevas Características Documentadas
- Control de comprobantes faltantes
- Facturación electrónica
- Sección de Docker con instrucciones de construcción y ejecución

## Impacto
- Mejor documentación del proyecto
- Optimización del proceso de CI/CD
- Mejora en el manejo de conceptos facturados
- Actualización de dependencias críticas

## Próximos Pasos
- [ ] Verificar la compatibilidad de las nuevas versiones de dependencias
- [ ] Probar la nueva configuración de Docker
- [ ] Validar el funcionamiento del repositorio ConceptoFacturado con los cambios realizados

## Labels
- documentation
- enhancement
- dependencies
- ci-cd

## Assignees
@daniel

## Milestone
v0.0.2

---

