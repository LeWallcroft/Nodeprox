# NodeProx — recuperación R0

QA-04 quedó validado sobre `8e6889afb3300ec1f596da977afeaff531c42335`
por [Quality Gates 51286708148](https://github.com/LeWallcroft/Nodeprox/actions/runs/51286708148),
7/7 `success`. Esta actualización documental es posterior a ese SHA; el
resultado de CI para el HEAD final debe verificarse por separado en el
[PR draft #84](https://github.com/LeWallcroft/Nodeprox/pull/84). Consultar el
[registro R0](https://app.notion.com/p/43fe75fe74268147bf5df2b70a5bf8e9)
para el estado operativo vigente. R0 no está completo. No autoriza R1,
merge, publicación ni producción.

- R0.2 y R0.2-B aprobados dentro de sus respectivos alcances.
- Rama: `codex/r0-readiness`.
- Base: `e5aeb67f2c2b6a4aa01ae6b5780bea3ee40c7720`.
- PERF-0 preservado: `10ce9e69456b4aab9c09bcad35aeea2e3eec1e37`.
- Respaldo privado: `F:\NodeProx\Backups\NP-RECOVERY-R02B-20261223`.
- Recuperación exacta de cinco archivos verificada; no es restauración de checkout.
- Tres tracked restituidos; dos documentos PERF-0 custodiados fuera del checkout.
- Documentación particular y DOC-02/DOC-03 incorporados sin cambios funcionales.
- QA-04 ajusta solo la expectativa E2E del origen multimedia configurado;
  conserva las aserciones de ruta, orden, publicación y privacidad.
- CI aportada por co-arquitecto: main workflow `40396053514`, PR #83 workflow
  `41568279775`, ambos 7/7 success; no reconsultados.

## Aprobado e implementado

La autorización permitió recuperación/custodia, fast-forward de main, rama R0,
documentación y validación sintética. La autorización de cierre de R0.3
incluye QA-04, dos commits locales separados, publicación exclusiva de esta
rama y PR draft si los runners de CI no generan cargos. El diff de la rama
queda limitado a `AGENTS.md`, `KNOWLEDGE.md`, este checkpoint, DOC-02/DOC-03 y
`tests/e2e/m4b-processing.spec.ts`. Sin cambios de código funcional, schema,
workflow, manifiestos ni lockfile.

## Validación local — 2026-12-23 UTC

| Comando | Resultado | Duración |
| --- | --- | --- |
| `pnpm install --frozen-lockfile` | PASS, sin cambio de lockfile | 3,128 s |
| `pnpm lint` | PASS, una advertencia preexistente en test Web | 4,862 s |
| `pnpm typecheck` | PASS | 28,843 s |
| `pnpm test --maxWorkers=1 --no-file-parallelism` | PASS, 1102 tests / 210 archivos | 151,195 s |
| `pnpm test:integration --maxWorkers=1 --no-file-parallelism` | PASS, 294 tests / 39 archivos | 199,308 s |
| `pnpm build` | PASS | 72,036 s |
| Playwright con configuración temporal aislada | FAIL, 6 passed / 1 failed | 72,192 s |

La primera corrida unitaria produjo 15 fallos por un override de origen de la
configuración del laboratorio; se conservó evidencia y se corrigió solo ese
override. No se tocaron código ni aserciones. Las suites usaron un worker por
capacidad local; el build conservó el script del proyecto.

E2E falló en `tests/e2e/m4b-processing.spec.ts:666`: espera el dominio público
fijo, mientras el laboratorio exige `PUBLIC_MEDIA_ORIGIN` local. Un diagnóstico
de solo lectura del resolver en la base sintética confirmó el origen local.
No se modificó la aserción ni se usó el dominio productivo para forzar PASS.

El smoke de production-images no se ejecutó: las imágenes existentes no están
vinculadas de forma verificable al SHA y no se reconstruyeron con la capacidad
ajustada del laboratorio. No atribuirles evidencia de esta revisión.

## Cierre QA-04 — evidencia posterior a la base

- Causa: el E2E comparaba las URLs publicadas con
  `https://media.nodeprox.org`, mientras el laboratorio aislado exige
  `PUBLIC_MEDIA_ORIGIN=http://127.0.0.1:3102`. CI utiliza el origen
  predeterminado del paquete de configuración.
- La expectativa toma el origen explícito del proceso de prueba, o el valor
  predeterminado de `@nodeprox/config` si no se define. La fuente esperada es
  independiente de la respuesta HTTP y del resolver. Se mantiene comparación
  exacta de protocolo, host y ruta para cada imagen.
- Regresión pura del contrato: 1/1 con el runner Playwright existente y
  `webServer: []`; cubre origen predeterminado, loopback y hostname alternativo,
  y rechaza protocolo, hostname, slug, capítulo y filename inesperados.
- El primer intento de esta regresión inició por error el backend del harness
  debido a la forma de pasar `--config`; el DSN sintético de loopback rechazó
  la conexión. La segunda ejecución con argumento separado pasó. Ambas
  salidas se conservaron fuera del checkout.
- El E2E local con servicios permanece **NO EJECUTADO**: Windows denegó dos
  métodos de renombrado reversible de `.nodeprox-storage`. `.env` se restauró
  inmediatamente; su hash y ACL coinciden. El storage no se movió. No se
  iniciaron contenedores ni se aplicaron migraciones en este intento.
- CI del primer candidato `8e6889a`: workflow `51286708148`, siete jobs
  `success` (`static`, `unit`, `integration`, `build`, `e2e`,
  `production-images`, `quality-gates`). El E2E completo pasó en el runner
  aislado de GitHub; no se atribuye esa ejecución al entorno local.
- Este cambio de HANDOFF se produce **después** de ese CI. La revisión final
  requiere su propio resultado de Quality Gates; no heredar automáticamente
  el 7/7 del SHA anterior. El laboratorio privado de R0.3 se conserva fuera
  del checkout para la trazabilidad; no publicar su contenido.

## Aislamiento y cierre verificados en la ejecución anterior de R0.3

- Entorno de proceso allowlisted, variables sintéticas y sin credenciales de proveedores.
- Archivos de entorno cargables y storage original custodiados reversiblemente;
  manifest privado y recuperación ante interrupción disponibles fuera del checkout.
- Integración: Testcontainers exclusivos, sesión `6e516156f3de`, puertos dinámicos;
  teardown comprobado. Su configuración existente publica puertos dinámicos en
  todas las interfaces; los DSN de prueba apuntaron al engine local.
- E2E: PostgreSQL/Redis propios, base inicialmente vacía, puertos 55432/56379
  en loopback; Web/API/transferencia 3100/3101/3102 también en loopback.
- Configuración Playwright temporal fuera del checkout; sin cambios de pruebas,
  aserciones, retries o timeouts.
- Procesos de prueba terminados; dos contenedores E2E y sus volúmenes propios
  retirados. Sin prune ni limpieza de recursos ajenos.
- Entorno original y 641 archivos de storage restaurados; hashes y ACL de
  archivos/directorios verificados. Respaldo original íntegro.
- Variables sintéticas no persistidas; el diff de aquella ejecución quedó
  limitado a cinco documentos.
- Sin acceso a VPS, datos o proveedores productivos.

## Reconciliación y fuentes

Se recuperó el informe original de 22 hallazgos desde la conversación Codex
«Auditar integralmente NodeProx», hilo `01a24a98-7772-7ef3-b7e1-c417a6388fb6`.
No se repitió la auditoría multiagente. Los 22 IDs están contrastados contra
esta base, con evidencia, invariantes, pruebas, impacto, prioridad y dependencias.

[Registro R0 y matriz completa en Notion](https://app.notion.com/p/43fe75fe74268147bf5df2b70a5bf8e9).
Evidencia local privada: directorio `lab` bajo
`F:\NodeProx\Backups\NP-RECOVERY-R02B-20261223-Recovery-20261223T072051Z`.
Incluye resultados JSON con comandos/horas/recursos, logs, diagnóstico del origen
y `r03-reconciliation.md`. No publicar manifiestos privados ni logs sin revisión.

## Pendientes y siguiente trabajo

- Verificar Quality Gates sobre el HEAD que incluye este checkpoint posterior
  a CI; documentar su SHA y siete conclusiones en el registro R0.
- QA-05/QA-06/OPS-05/DOC-04 son propuestas de harness reutilizable, exposición
  de puertos, CI de imágenes y procedimiento reproducible; no se implementan
  como cambios de sistema en esta revisión.
- Resolver contratos de eliminación/replacement, identidad física, presupuesto
  de eventos y reconciliación de admisión con CORE-HARDENING y Debt Register.
- Los hotfix históricos no prueban corrección estructural ni el estado actual
  de los cuatro casos productivos restantes. No se revalidaron en producción.
- Las decisiones de publicación externa, multimedia y Desktop/Portal requieren
  aprobación propia; no se implementaron.
- CORE-HARDENING sigue Proposed. CI aprobada no cierra estos hallazgos.
