# NodeProx — fuentes autorizadas

Índice de fuentes; no sustituye sus contratos ni concede autorización operativa.

## Gobierno y decisiones

- [IA LOCAL](https://app.notion.com/p/42fe75fe7426812aa1fcf6026984b65a):
  metodología Skills-first y configuración instalada.
- [NodeProx](https://app.notion.com/p/3b3e75fe742680a3845bd19f4a00353f): índice del proyecto.
- [DEV-WORKFLOW-01](https://app.notion.com/p/3f7e75fe742681c69666f4f9b042ad12): checkout canónico.
- [Technical Debt Register](https://app.notion.com/p/3e3e75fe742681ae8e72d2de3939ec04): deuda y fases de remediación.
- [CORE-HARDENING-001](https://app.notion.com/p/41fe75fe742681ccbe2ddadbf2b77915): decisiones propuestas e incidentes; comprobar su estado antes de actuar.
- [OPT-PIPE](https://app.notion.com/p/405e75fe742681f5a658ec271311d5da): perfilado e instrumentación Worker; separar historia de runtime actual.

## Contratos versionados

- [README](../../README.md) y [arquitectura](../architecture/README.md).
- [Autorización](../architecture/AUTHORIZATION.md).
- [Chapter lifecycle](../architecture/CHAPTER_LIFECYCLE.md).
- [Integridad asíncrona](../architecture/ASYNC_INTEGRITY.md).
- [Transferencia B2](../architecture/b2-direct-upload.md).
- [Quality Gates](../development/QUALITY_GATES.md).
- [Despliegue](../deployment/V1_DEPLOYMENT.md).

## Fuentes ejecutables

- [Máquina de estados](../../packages/types/src/chapter-state.ts) y
  [persistencia atómica](../../database/chapter-state-transition.ts).
- [StoragePort](../../packages/storage/src/port.ts).
- [Schema](../../database/schema/index.ts) y [migraciones](../../database/migrations/).
- [Composición API](../../apps/api/src/composition/) y [Worker](../../apps/worker/src/composition/).
- [Allowlist Web](../../apps/web/lib/api/proxy-allowlist.ts).
- [Workflow](../../.github/workflows/quality-gates.yml).

Consultar [HANDOFF](HANDOFF.md) para el estado dinámico de recuperación.
Clasificar propuestas, decisiones aprobadas, implementación y evidencia operativa
por separado; revalidar referencias cuando cambie la revisión.
