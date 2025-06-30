# Issues Activos - Servicio Core

## #93: feat: Implement Snapshot Module and Update Dependencies
**Creado:** 2025-06-30T17:24:56+00:00

**Labels:** documentation, feature, dependencies

This issue tracks the implementation of the new Snapshot module and related dependency updates.

**Changes include:**

*   **Version Update:** Project version bumped to `0.1.0` in `pom.xml`.
*   **Dependency Updates:**
    *   Spring Boot updated to `3.5.3`.
    *   Kotlin updated to `2.1.21`.
    *   Spring Cloud updated to `2025.0.0`.
    *   OpenPDF updated to `2.2.3`.
    *   SpringDoc OpenAPI updated to `2.8.9`.
    *   ModelMapper updated to `3.2.4`.
    *   MySQL Connector updated to `9.3.0`.
    *   Added `feign-hc5` dependency.
*   **New Snapshot Module:**
    *   New controller: `src/main/java/eterea/core/service/controller/SnapshotController.java`
    *   New model: `src/main/java/eterea/core/service/model/Snapshot.java`
    *   New DTO: `src/main/java/eterea/core/service/model/dto/snapshot/ProgramaDiaSnapshot.java`
    *   New repository: `src/main/java/eterea/core/service/repository/SnapshotRepository.java`
    *   New service: `src/main/java/eterea/core/service/service/SnapshotService.java`
*   **Service Modifications:**
    *   `src/main/java/eterea/core/service/service/extern/FacturacionElectronicaService.java`: Integrated `SnapshotService` for logging and snapshot creation.
    *   `src/main/java/eterea/core/service/service/facade/FacturacionService.java`: Integrated `SnapshotService` for logging and snapshot creation within transaction.
    *   `src/main/java/eterea/core/service/service/facade/VouchersService.java`: Minor change to `Objects.requireNonNull` for `voucher.getNumeroVoucher()`.
*   **Documentation Updates:**
    *   `CHANGELOG.md`: Updated to reflect version `0.1.0` and details of the new features and dependency changes.
    *   `README.md`: Updated with new version badge, dependency versions, and mention of "Gestión de Posiciones IVA" and "Snapshot Module".


---

