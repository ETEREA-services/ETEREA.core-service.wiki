# Issues Activos - Servicio Core

## #101: chore(docs): Restaurar pipeline de documentación y diagramas
**Creado:** 2025-07-05T15:21:55+00:00

**Labels:** bug, documentation

## Resumen
Se restauran los archivos de documentación y el pipeline de GitHub Actions que se perdieron accidentalmente.

## Cambios Específicos
- **Restaurado:**
  - Se ha vuelto a añadir el workflow `.github/workflows/generate-docs.yml`.
  - Se han recreado todos los diagramas de arquitectura y de dominio en `docs/diagrams/mermaid/`.
- **Eliminado:**
  - Se eliminó el antiguo workflow `.github/workflows/pages.yml`.
  - Se eliminaron los scripts de Python (`fetch_github_data.py`, `generate_docs.py`, `generate_wiki.py`) que ya no se utilizaban.
  - Se eliminaron archivos de configuración de `docs/` que ya no son necesarios (`_config.yml`, `index.md`).

## Impacto
- Se recupera la capacidad de generar la documentación del proyecto de forma automática a través de GitHub Pages.
- Se limpia el repositorio de scripts y configuraciones obsoletas.


---

