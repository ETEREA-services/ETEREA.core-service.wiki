# Issues Activos - Servicio Core

## #95: feat(snapshot): Implementación del módulo Snapshot y actualización de dependencias
**Creado:** 2025-07-01T21:38:37+00:00

**Labels:** documentation, feature, dependencies

## Descripción

Se ha implementado el nuevo módulo de **Snapshot** para registrar estados de transacciones y se han actualizado varias dependencias del proyecto. Esta issue resume los cambios realizados.

## Cambios Principales

- **Nueva Funcionalidad (feature):**
  - Se ha añadido el módulo de `Snapshot` que incluye:
    - Nuevas entidades: `Snapshot` y `Track`.
    - Nuevos repositorios: `SnapshotRepository` y `TrackRepository`.
    - Nuevos servicios: `SnapshotService` y `TrackService`.
  - Se ha integrado el campo `trackUuid` en los siguientes modelos para el seguimiento de transacciones:
    - `ArticuloMovimiento`
    - `ClienteMovimiento`
    - `CuentaMovimiento`
    - `RegistroCae`
    - `Reserva`
    - `ReservaArticulo`
    - `ValorMovimiento`
    - `Voucher`
    - `VoucherProducto`

- **Actualización de Dependencias (dependencies):**
  - Se han actualizado las siguientes dependencias en `pom.xml`:
    - Spring Boot: `3.4.5` -> `3.5.3`
    - Spring Cloud: `2024.0.1` -> `2025.0.0`
    - Kotlin: `2.1.20` -> `2.1.21`
    - OpenPDF: `2.0.3` -> `2.2.3`
    - SpringDoc OpenAPI: `2.8.8` -> `2.8.9`
    - ModelMapper: `3.2.3` -> `3.2.4`

- **Documentación (documentation):**
  - Se ha actualizado el `CHANGELOG.md` con los detalles de la nueva versión `0.2.0`.
  - Se ha actualizado el `README.md` para reflejar la nueva versión y el módulo de `Snapshot`.

## Commits Relevantes

- `3f0ed58`: feat(snapshot): implementar módulo y actualizar dependencias
- `19e6603`: Merge pull request #94 from ETEREA-services/93-feat-implement-snapshot-module-and-update-dependencies


---

