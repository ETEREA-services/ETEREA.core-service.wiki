# Issues Activos - Servicio Core

## #97: Release 0.3.0 Changes and Updates
**Creado:** 2025-07-02T22:37:00+00:00

**Labels:** documentation, feature, dependencies, refactor

This issue tracks the changes introduced in release 0.3.0.

**Key Changes:**

*   **Version Update:**
    *   `pom.xml`: Project version updated from `0.2.0` to `0.3.0`.
    *   `README.md`: Version badge updated to `0.3.0`.
*   **Documentation Updates:**
    *   `CHANGELOG.md`: New entries for version `0.3.0` added, detailing new features, fixes, refactors, and documentation updates.
    *   `README.md`: Description and features list updated to include "Implementación de HATEOAS" and "Sistema de replicación de códigos de barras".
*   **Dependency and Environment Updates:**
    *   `pom.xml`: Java version updated from `21` to `24`, Kotlin version from `2.1.21` to `2.2.0`.
    *   `Dockerfile` and `Dockerfile.local`: Base images updated to `eclipse-temurin:24-jre-alpine`. `Dockerfile.local` also updates Maven version to `3.9.9`.
    *   `.github/workflows/maven.yml`: Java version for CI/CD updated to `24`.
*   **Tracking/Snapshot Module Refactoring:**
    *   `src/main/java/eterea/core/service/controller/SnapshotController.java` has been deleted.
    *   `src/main/java/eterea/core/service/controller/TrackController.java` has been added, suggesting a refactoring or renaming of the snapshot/tracking functionality.
    *   Multiple service and controller files (`MakeFacturaController.java`, `MakeFacturaProgramaDiaController.java`, `VouchersController.java`, `FacturacionElectronicaService.java`, `ContabilidadService.java`, `FacturacionService.java`, `MakeFacturaProgramaDiaService.java`, `VouchersService.java`) have been modified to integrate `Track` objects and adjust method signatures related to `Snapshot` and `Track` handling.
    *   Some `@Transactional` annotations were removed from service methods.

**Relevant Commits:**

*   `0db3dbdc622b42853ef66bbed319bd6650c06802` - Merge pull request #96 from ETEREA-services/95-featsnapshot-implementación-del-módulo-snapshot-y-actualización-de-dependencias
*   `e7ad3e4d00b655ffad866dad6e1f83ead12595ee` - feat(snapshot): implementar módulo de snapshot y actualizar dependencias
*   `19e6603cd423ea81e6d554743e2ddb817e9b6656` - Merge pull request #94 from ETEREA-services/93-feat-implement-snapshot-module-and-update-dependencies


---

