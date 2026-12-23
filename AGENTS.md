# NodeProx — instrucciones particulares

Complementa las instrucciones globales. Consultar `README.md`,
`docs/architecture/README.md` y `docs/context/KNOWLEDGE.md` antes de ampliar alcance.

## Arquitectura y autoridad

- Mantener el monolito modular y los composition roots de API y Worker.
- PostgreSQL es la autoridad del estado durable. Redis/BullMQ transporta trabajo;
  la aceptación de un job no demuestra su finalización persistida.
- Conservar dominio, aplicación, puertos e infraestructura separados.
- Las decisiones aprobadas expresan intención; código, schema y workflows
  acreditan implementación. Registrar discrepancias sin resolverlas por suposición.
- Distinguir propuestas arquitectónicas de contratos aprobados e implementados.

## Contratos críticos

- Reutilizar `packages/types/src/chapter-state.ts` y la transición atómica existente;
  no crear una segunda máquina de estados.
- Preservar outboxes, identidad de trabajos, correlación e idempotencia.
- Reutilizar `StoragePort`, `UploadTransferPort` y resolución por `StorageProfile`;
  no eludir estos contratos mediante accesos directos a proveedores.
- Preservar transferencia ZIP directa y la frontera de publicación de medios.
- La API decide autorización. Mantener RBAC y autorización contextual en servidor;
  las capacidades del cliente no confieren permisos.
- Mantener deny-by-default en la allowlist del proxy Web.
- Los fallos técnicos de autorización no pueden convertirse en concesiones.

## Git y operaciones

- Único checkout: `F:\NodeProx\Repositorio\Nodeprox-main-review`.
- Respetar DEV-WORKFLOW-01: sin clones ni worktrees paralelos.
- Registrar rama, HEAD y cambios; preservar trabajo ajeno y aprobar su disposición.
- Mantener separados los cambios con distinto propósito funcional.
- No ejecutar migraciones, reconciliación ni smoke de proveedores como consecuencia
  implícita de una validación local.

## Validación

- Usar Node compatible con `engines` y pnpm fijado por `packageManager`.
- Consultar `docs/development/QUALITY_GATES.md` y el workflow real.
- Integración usa Testcontainers PostgreSQL 17 y Redis 7 exclusivos.
- E2E migra la base y arranca API/Worker. Exigir DSN sintético, servicios exclusivos,
  ausencia de credenciales externas y protección del storage local existente.
- Comprobar carga automática de archivos de entorno y variables de procesos hijos;
  un shell sin variables no demuestra aislamiento.
- Registrar SHA, diff, entorno y resultados; separar evidencia actual e histórica.
- No atribuir resultados de otra rama o de CI a la validación local.
