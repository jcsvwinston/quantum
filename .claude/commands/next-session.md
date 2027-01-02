# /next-session — arranque de sesión para Quantum (paraguas)

> Comando de arranque para Claude Code en el repo **`quantum`** (el paraguas).
> Audita el estado real de la suite y ancla la sesión al foco correcto.
> No es el `/next-session` de Quark ni el `/resume` de Nucleus: aquí coordinas
> la suite, no tocas el código de los productos.

## 0. Qué es Quantum (recordatorio de una frase)

Suite de tres productos Go que se desarrollan por separado y se coordinan bajo un
paraguas: **Nucleus** (framework web, el host), **Quark** (ORM, usable en solitario)
y **Orbit** (admin que monta in-process en Nucleus). El repo `quantum`
**coordina, no contiene**: fija el trío compatible (`versions.yaml`) y da un
`go.work`. Detalle en [`README.md`](../../README.md) y [`docs/ROADMAP.md`](../../docs/ROADMAP.md).

## 1. Protocolo de arranque (hazlo SIEMPRE antes de tocar nada)

1. **Lee** [`versions.yaml`](../../versions.yaml) (el set certificado vigente) y
   el §3 de abajo (estado vigente + las DOS últimas sesiones; lo anterior
   está archivado en `docs/handoff/` y NO se carga: se busca con grep). [`docs/ROADMAP.md`](../../docs/ROADMAP.md)
   guarda las cinco fases, **todas cerradas** desde Quantum 1.0.0: hoy el
   trabajo entra por **arcos**, no por fases.
2. **Audita el estado real.** Lo de abajo lo resume en un comando, que no
   escribe nada:

   ```
   bash scripts/estado.sh          # set, arcos, próxima sesión, checkout, PRs
   bash scripts/estado.sh --breve  # sólo el titular
   ```

   Lo que hace por dentro, por si hay que mirar una pieza suelta:
   - `git submodule status` — ¿siguen los submódulos en el trío de `versions.yaml`?
   - `git -C quark describe --tags`, idem `nucleus`, `orbit` — ¿coinciden con `workspace_pins`?
   - `go build $(bash scripts/gowork-patterns.sh)` (el root del workspace no es un
     módulo; los patrones explícitos salen del go.work, que cubre los 26 módulos).
   - `gh pr list` y `gh issue list` en los cinco repos (quantum, quark, nucleus,
     orbit, quantum-app) — qué quedó abierto.
   - `scripts/suite-integral.sh` si vas a certificar o sospechas deriva; la lane
     semanal (§5) ya la corre los lunes.
3. **Reconcilia** con el §3: ¿qué arco quedó a medias y cuál es el siguiente?
   Los pendientes con destinatario están en el §5.
4. **Abre el plan del arco**: [`docs/planes/`](../../docs/planes/README.md) lleva
   el contrato de sesión —qué comando responde a cada pregunta, qué NO decide
   una sesión sola, qué deja escrita al terminar— y, por arco, el troceado en
   sesiones con su precondición y su criterio de hecho. **Es lo que hace que
   una sesión pueda trabajar sin recordar la anterior.** El arco siguiente
   tiene su fichero; los demás se trocean al empezarlos, y siempre por una
   sesión de medición: las tres veces que se planificó sin medir, la medición
   corrigió el plan.
5. **Propón el foco** de la sesión (una sesión concreta del arco, no «el
   arco») antes de trabajar, y deja que el responsable lo confirme.

## 2. Reglas duras que NO se rompen (mismas que el brief de Fase 0 y los QADR)

1. **Cada producto en su repo; `quantum` solo coordina** (no contiene código). [QADR-0001]
2. **Versionado en dos niveles**: el número Quantum nunca falsea el `vX.Y.Z` real
   que la gente instala. [QADR-0002]
3. **Docs**: la fuente vive en cada repo; el sitio unificado *ensambla*, no posee. [QADR-0003]
4. **Anti-hype**: sin superlativos de marketing —afirmaciones exageradas de
   madurez o de rendimiento— en commits, README, ADRs ni roadmap. La cultura
   anti-hype se hereda de Quark; el grep de esos términos debe seguir vacío (por
   eso este propio fichero no los nombra en literal).
5. **`go.work` es solo dev local**; sin `replace` en los `go.mod` de los productos.
6. **Quark sigue usable en solitario**; nada lo obliga a depender de Nucleus/Orbit.
7. **Conventional Commits**; trabaja en rama y abre PR (no commitees directo a `main`).

## 3. Estado al cierre (2026-11-19, GENERACIÓN 1 CONGELADA EN QUANTUM 1.45.0 — QADR-0011: el 2.0 es una segunda generación en `the-quantum-platform/quantum`; F0 y F1-a…F1-d hechas; F1 fusionada en `main` del repositorio nuevo y F2-a, F2-b (PR 5 y 6, fusionados) F2-c, F2-d (PR 7 y 8, fusionados) **F2 CERRADA: `v2.0.0-alpha.0` del esqueleto publicada y verificada**; **F4-1 hecha (PR 16): el esqueleto del sitio de documentación**; decisiones de quark respondidas (PR 17); **F3-Q1…Q16 hechas y FUSIONADAS en `main` (PR 18…23, 25…38; los PR 36, 37 y 38 fusionados el 2026-12-01, en verde, al reponerse la cuota de Actions)**; F3-Q17/Q18 fusionadas y la puerta de Quark verde; **F3-N1…N4 fusionadas (PR 44…47) y F3-N5 hecha (PR 48, sin fusionar) el 2026-12-12**; siguiente: **F3-N6**)

### Estado vigente (léelo entero; es lo único que hace falta para arrancar)

- **DESDE EL 2026-11-17, ANTES QUE NADA: la generación 1 está congelada y
  el trabajo sigue en OTRO repositorio.** QADR-0011
  ([`docs/adr/QADR-0011-segunda-generacion-en-repo-nuevo.md`](../../docs/adr/QADR-0011-segunda-generacion-en-repo-nuevo.md),
  quantum#328): sin usuarios, el 2.0 deja de ser un major de estos repos y
  pasa a ser la segunda generación, construida sin histórico en
  **`github.com/the-quantum-platform/quantum`** (organización del
  propietario; privado hasta que sirva para desarrollar aplicaciones;
  Apache-2.0). Clon local: `~/GolandProjects/the-quantum-platform/quantum`
  (NO confundir con este checkout, `~/GolandProjects/quantum`). **Quantum
  1.45.0 es el último set: no hay más trenes**, ni `M1`, ni sesiones `V-*`;
  la rama `docs/a12-decisiones-m1-s0` (D26…D38) se queda sin fusionar como
  registro; los repos de la generación 1 se quedan en la cuenta del
  propietario y de ellos se aprovecha por copia todo lo que se pueda.
  **Dónde está el estado de la segunda generación**: en el repositorio
  nuevo, rama `design/f1-foundations` (su `main` aún no existe: nace con el
  esqueleto de F2) — quince ADR en `docs/adr/` (los once fundacionales: un repo y un número de
  versión con rutas `/v2`; Quark con vida propia; núcleo ligero con
  capacidades como módulos por `nucleus.Part`; permisos propios con
  denegar por defecto; sólo YAML y entorno; interfaz mínima de
  observación; validador propio; `net/http`; carpeta `modules/` con
  migraciones por módulo y división por tipo por defecto; nada oculto;
  CRUD como atajo sobre modelos Quark), un prototipo que los puso a prueba
  (`nucleus/`, `nucleus/data/`, `internal/spike/`, 19 tests) y la misma
  aplicación en Gin, Echo y Fiber (`internal/spike/compare/`). El `go.work`
  de esa rama apunta al quark de ESTE checkout y sólo compila en esta
  máquina. **Las siete fases** (QADR-0011): F0 hecha y **F1-a hecha el
  2026-11-18** (inventario hereda/tira y sus 23 preguntas respondidas: PR 1
  del repositorio nuevo, con el contrato de sesión de la generación 2 en su
  `docs/plan/README.md` y los ADR-0012…0015); **F1-b hecha el mismo día** (la primera hora
  medida: PR 2, con los objetivos de F5 aceptados); **F1-c hecha el 2026-11-19** (la API
  pública en papel con declaraciones que pasan `go vet`: PR 3; las cuatro
  enmiendas de ADR y los nueve puntos, decididos el 2026-11-19); **F1-d
  hecha el 2026-11-19** (125 sesiones de F2, F3 y F4 en
  `docs/plan/sessions/`: PR 4); las doce decisiones previas a F2,
  respondidas el mismo día; los PR 1…4 fusionados con squash y la rama por defecto
  renombrada a `main` el 2026-11-19; **F2-a hecha el mismo día** (PR 5); F2-b…F2-j (PR 6 a 14, fusionados); **F2
  cerrada el 2026-11-19 con `v2.0.0-alpha.0` publicada**; lo siguiente
  son las decisiones de quark (Q-A1 la primera) y F3-Q1, o F4-1 (el
  esqueleto del sitio, que no necesita producto; Pages no está
  disponible en privado y faltan los valores de «Calm teal»); se
  trabaja en el repositorio nuevo. Presentación decidida: lema «The Power of
  Simplicity.», todo lo público en inglés, sitio en GitHub Pages de la
  organización, comparativas como apartado de la documentación, dirección
  visual A («Calm teal»); maqueta en
  https://claude.ai/artifact/NbGBKqLMPg5Kf9vGQikbac (privada). **Lo que
  sigue de este §3 describe la generación 1 tal como quedó**: vale como
  inventario de lo que hay para heredar, no como plan.

- **Set certificado: Quantum 1.45.0** (2026-11-13/16, fuera de cadencia:
  el propietario pidió seguir avanzando el viernes 13 y el set adelanta la
  cadencia del lunes 2026-11-23; razón escrita en `status:`) — quark
  v1.19.1 (CLI v1.3.1, los cinco drivers v0.3.3), nucleus v1.36.0
  (`cmd/nucleus` v1.36.0 en lockstep y los dieciséis módulos en patch,
  `providers/tasks-asynq` v0.1.1 incluido) y orbit v1.22.0 (UN solo corte
  por primera vez en cinco trenes: `datasource`, `ui` y `proto` no se
  movieron), tal como los lista `versions.yaml` (la fuente; no copies
  números de aquí). `declared_lags` vacío. `suite-integral --cierre`
  **60 de 60**. Publica **`D9-N` y `D10-O` de A12, lo último que la
  precondición de `M1` esperaba**: `generate module` escribe las filas de
  política comentadas sobre un root sin enforcer (D9, NU-127), el lector
  de `doctor` lee todo el paquete `main` y `cmd/`, `makemigrations` deriva
  el par de los modelos Quark a través de la CLI de quark (`DX-N3n2`,
  NU-170); `quarkdatasource.Register` toma opciones tipadas (D10) y un
  campo excluido sale de todas las filas (OR-150, `DS-18` 73 de 73);
  `migrate create --from-models` rinde el DDL idempotente de cada motor
  (QK-101). El PR de set subió `umbrella-admin-posture` a 73, puso «73 of
  73» en why-quantum y regeneró la guía de migración (34 avisos). **Es el
  primer tren conducido por el propietario desde su terminal** (el
  clasificador de permisos de la sesión deniega las fases que publican).
  Sus trampas, en la sección 1.45.0 de `scripts/train/README.md`.
- **ANTES DE NADA, abre [`docs/planes/`](../../docs/planes/README.md).** Es el
  contrato de sesión —los cinco comandos que dicen dónde estamos, qué fichero
  manda para cada pregunta, qué NO decide una sesión sola y las tres
  escrituras que deja al terminar— y lleva el troceado del arco en curso. Con
  él, una sesión no necesita reconstruir contexto con criterio propio.
- **La ventana hasta el 2.0, decidida el 2026-11-16 (D14…D25, §3.3 del
  contrato; sección «La ventana hasta el 2.0» del plan de A12)**: **`M1-S0`
  está hecha** (su PR, en el registro de sesiones del plan de A12): `M1` son
  23 sesiones más el tren (con un tramo 1.x de 18 sesiones como precondición),
  en la sección «`M1-S0` — el major, medido y troceado» del plan de A12, cada
  una con precondición y criterio como comando; el primer commit del major de
  cada repo es la ruta `/v2` (`M1-V2-Q` → `M1-V2-N` → `M1-V2-O`) y antes va un
  tramo 1.x (`M1-V2-P`, `M1-T-P/O/N/Q`, `M1-T-LINT-Q/N/O/P`, `M1-G-P/Q/N/O`,
  `M1-G-F1…F5`) y las decisiones D26…D38 del bloque `M1-S0` del §3.3 del
  contrato (dos antes del primer commit: D26, el número 2.0.0 en los 24
  módulos v0.x, y D27, cómo aterriza el major en `main`; D28, el lint del `!`,
  antes de `M1-T-LINT-*`; D29…D33 —las tres correcciones que amplían avisos,
  `AutoMigrate`, DEP-014, la arista raíz → `quarkdatasource`, el último tag
  v1— delante de la sesión que las cita; la regla D2 de la política de
  deprecación se aplica tal como está aprobada, con `M1-G-F1…F5`). La
  secuencia es ahora: en paralelo por repo y en sets 1.x, las diez «sesiones
  cortas» del §2.2 del contrato en sets 1.x (NU-129, NU-131, NU-108; OR-71,
  OR-74, OR-75, OR-76; QK-54, QK-68, QK-69) → lo aditivo de las 32 dimensiones
  por debajo del 5 que `M1-S0` marcó como corto (64 elementos en 42 sesiones
  `V-*`), en sets 1.x (QADR-0010: nada rompiente) → `M1` en enero de 2027 →
  2.0.0 no antes del 2027-02-07 → `R2` COMPLETA como `R1` → A13. **Lo que no
  es código y también entra**: la política de soporte publicada sin LTS y con
  la ventana de suite mandando sobre las cuatro `SECURITY.md` (D21, D22:
  sesión de docs con calendario YAML, guard `umbrella-release-calendar`,
  campos del manifiesto y un QADR nuevo; cierra QM-25); la protección de
  `main` en los cuatro repos como la de nucleus, con «Allow auto-merge» (D23;
  antes, el PR de orbit que lleve el refresco de la matriz de módulos a un PR
  y un job agregador en el paraguas; los ajustes los ejecuta Carlos con los
  comandos del §5); Discussions sólo en quantum (D24, comprobado activo el
  2026-11-16: QM-42 hecho, quantum#324); la nota de Scorecard publicada (D25,
  quantum#320); y el guard `umbrella-migration-guide` (D14, quantum#321).
  **Trampa de calendario**: la excepción de govulncheck para GO-2026-6909
  caduca el 2026-12-31; si el 2026-12-15 la base de datos de Go sigue sin
  registrar v0.5.2 como arreglada (golang/vulndb#6909, cerrada el 2026-11-15
  con el cambio pendiente), un chore PR en nucleus la mueve al 2027-03-31
  (D19).
- **Trabajo por arcos del plan 5/5**: A1…A10 CERRADOS (1.28.0 … 1.39.0).
  **A10 (Testing y OpenAPI de primera clase) se cerró el 2026-10-05 en
  Quantum 1.39.0** (nucleus v1.31.0), en once sesiones del 2026-09-25 al
  2026-10-05 (nucleus#574…#586): banco `nucleus/internal/apibench` de **12 a
  46 de 46**. Lo que dejó: el kit de test completo (cliente con sesión,
  datos, dobles, `CheckModule`); el documento OpenAPI derivado de las rutas,
  los structs y la seguridad (`WithOpenAPIDocument`), exigido
  (`WithOpenAPIValidation`, `AssertConforms`, `nucleus openapi --check`) y
  con cliente TypeScript generado por un generador propio en Go; endpoints
  tipados (`nucleus.Handle`); problem+json junto al sobre;
  `Provide`/`Resolve` y `DependsOn`. El gate corre en la lane
  `suite-starter` de nucleus (obligatoria) y lo vigila
  `umbrella-api-posture`. Detalle en
  [`docs/planes/A10-testing-y-openapi.md`](../../docs/planes/A10-testing-y-openapi.md).
  **A11 (Extensibilidad y catálogo) y A12 (Rendimiento, re-auditoría y
  cierre a 5) EN CURSO** desde el 2026-10-04, con sus `S0` hechas y sus
  troceados en
  [`docs/planes/A11-extensibilidad-y-catalogo.md`](../../docs/planes/A11-extensibilidad-y-catalogo.md)
  (33 sesiones en carriles N/O/Q/W) y
  [`docs/planes/A12-rendimiento-reauditoria-cierre.md`](../../docs/planes/A12-rendimiento-reauditoria-cierre.md)
  (12 sesiones; sus cuatro decisiones APROBADAS por Carlos el 2026-10-06, y
  **`M0` en marcha desde el 2026-10-16**: `M0-S0` contó el major al pin y
  lo troceó en `M0-Q` ∥ `M0-N` ∥ `M0-G` → `M0-O` → `M0-E`; la lista cerrada
  del major, con el estado de cada aviso, es el §3.0 de
  [`docs/planes/quantum-2.0.md`](../../docs/planes/quantum-2.0.md), que
  desde `M0-G` (quantum#285, fusionado) lee `umbrella-deprecations`
  junto con los avisos `active` sin marca; y sus **ocho decisiones D1…D8
  las tomó Carlos el 2026-10-16** (§3.3; D5 contra la recomendación:
  `pkg/model` se retira en el 2.0 y con él el adaptador `datasource/nucleus`
  de orbit), así que ninguna fila queda en `decisión`; **`M0-N` está hecha
  (nucleus#630, fusionado el 2026-10-16: nueve avisos, trece marcas,
  `WithErrorEnvelope()`, `router.Wrap`)**, **`M0-Q` también** (quark#470 y
  quark#471: DEP-2026-004…010), **y `M0-O` completa** (orbit#568 (a) y
  orbit#570 (b), publicadas en 1.42.0: orbit estrena `docs/deprecations/`
  con DEP-2026-001 y 002, la salida `AllowSharedAgentCertificate`, las
  marcas del adaptador y el aviso al montar, el `LIKE` escapado de
  `quarkdatasource`, `api.ts` leyendo problem+json y `router.Wrap` en sus
  dos llamadas); del §3.0, 23 filas `publicado` al pin de 1.42.0 y las 7
  de quark `en main` hasta la primera release de quark posterior a
  v1.17.0. **Y `M0-E` hecha el 2026-10-23**: el ensayo del major en
  ramas `dry-run/2.0` de los tres hermanos (en origin, sin PR), con orbit
  compilando y pasando sus tests contra quark y nucleus `dry-run/2.0`;
  **`M0` queda hecha**. Lo que el ensayo midió y el §3 no decía está en la
  sección «`M0-E` — el ensayo del major, medido» del plan y en el §3.5 y
  las decisiones D9…D11 del contrato: la ruta `/v2`, la DX al 5 (§2.1)
  como prerrequisito de retirar `pkg/model`, quark en el grafo de la raíz
  de orbit, y una lista de `fix` de 1.x que van ANTES del major. **Y `R1`
  hecha el 2026-10-27** (quantum#294): la re-auditoría completa sobre el pin de
  1.42.0 con el método de `R0` —siete auditores y siete revisores
  adversariales como workflows de agentes—, en
  [`docs/auditoria/reauditoria/2026-10-23/`](../../docs/auditoria/reauditoria/2026-10-23/README.md):
  media de las 36 dimensiones 2,79 → 4,12 (ninguna baja, tres en 5), 122
  hallazgos nuevos en el registro (0 P0, 4 P1: OR-78, OR-79, OR-80, OR-99;
  24 P2; 94 P3), cuatro volteos al §3.0 del 2.0 (filas 31–34 `por
  escribir`), y el veredicto del gate: **32 dimensiones por debajo del 5**
  (lista en el README, una línea cada una; `R2` la convierte en A13).
  **Y `M0-R` hecha el 2026-11-03** (sección «`M0-R`» del plan): los
  cuatro avisos de `R1` `en main` con su salida en 1.x (quark#476 con el
  token nuevo `quark:"literal_column"`, orbit#576, #578, #582) y los P1 de
  orbit arreglados en 1.x (OR-78 orbit#579, OR-79 #581, OR-99 #577;
  OR-80 tiene salida en 1.x en #578 pero sigue `abierto` hasta el volteo
  de `M1`, como QK-45). Del §3.0, 23 `publicado` y **11 `en main`** (las
  siete de quark, re-fechadas al 2027-02-07 en quark#476, y las cuatro de
  `M0-R`): ninguna `por escribir`; **las once las publicó Quantum 1.43.0
  el 2026-11-07**. En 1.x antes de `M1`: la DX al 5, los `fix` de 1.x de `M0-E` (OR-144 entre
  ellos), el registro de proveedores de `pkg/tasks` y las sesiones de 1.x
  de D9 y D10 —`D9-N` y `D10-O`, hechas el 2026-11-13 y por publicar—). **Y
  `M0-F` hecha el 2026-11-07** (sección «`M0-F`» del plan): los `fix` de
  1.x portados desde `dry-run/2.0` — quark#479 (QK-70), orbit#584 (OR-89),
  #585 (OR-141), #586 (OR-144 y las coerciones), nucleus#639 (el bump de
  `crewjam/saml` a v0.5.2 por **GO-2026-6909** y, decidido por Carlos el
  mismo día (NU-155, opción 1), el gate `scripts/ci/govulncheck_gate.sh`
  en la lane SAML: excepciones acotadas a un id, módulo y versión, con
  fecha, que se retiran solas cuando la base de Go registre la versión
  arreglada) y nucleus#638 (el registro de proveedores de `pkg/tasks`,
  que hace a nucleus MINOR) en `main`; las notas de v1.34.0 y el snapshot
  en nucleus#640 (publicado en 1.43.0). **Y la DX al 5 (§2.1) EN CURSO
  desde el 2026-11-08**: `DX-0` la contó punto a punto al pin de 1.43.0 y
  la troceó (sección «La DX al 5 — medida y troceada» del plan): sólo el
  **bloque A** desbloquea `M1` —`DX-N1` (los generadores y
  `nucleustest.Make` sobre quark, NU-137), `DX-N2` (las nueve páginas del
  sitio de nucleus que enseñan `pkg/model`) y `DX-S1` (`nucleus new --with
  orbit` monta el panel sin `DataSource`, NU-159)—; `DX-Q1` (receta en los
  `Err*` de quark y su deriva), `DX-N3`, `DX-Q3` y `DX-Q4` suben la nota de
  `R2` sin bloquear nada; las dos consultas del banco que faltan (58 de
  60) son del 2.0 (DEP-2026-008). Dos decisiones nuevas al propietario en
  el contrato: D12 (`Make` con doble gramática, hecha como propuesta
  porque nucleus no depende de quark) y D13 (la forma del playground).
  **El bloque A entero, `DX-Q1` y `DX-Q3` entraron en `main` el mismo
  2026-11-08** (nucleus#644, #646, #647; quark#481, #482, #484; sesión del
  2026-11-08, archivada) y **Quantum 1.44.0 los publicó el 2026-11-11**
  con `tasks-asynq` v0.1.0 y D12/D13. **Quantum 1.45.0 publicó `D9-N` y `D10-O` el 2026-11-16**; D11 es del 2.0 y la ejecuta `M1`. Delante de `M1` quedan `M1-S0`, las diez cortas del §2.2 y lo aditivo de la ventana (D14…D25, el bullet de la ventana).
  Decisiones de Carlos para A11: ejemplos como fixtures probados,
  construir saml/redis-cache/sentry (Stripe se construyó y se
  retiró el 2026-10-06: los pagos quedan en la aplicación), catálogo de `nucleus add`
  embebido y fijado a la release. El estado de cada sesión (hecha, PR
  abierto, fusionada) está en el registro de sesiones de cada plan; la cola
  de integración de esta noche, en la sesión de abajo.
- **Lo que A7 enseñó, y vale para cualquier arco**: **escribir la
  documentación es una MEDICIÓN, y más severa que el banco.** El banco conduce
  el código; la doc obliga a afirmar qué hace, y una afirmación se contrasta.
  Redactar la doc pública que las sesiones debían y las notas de la versión
  destapó **nueve defectos que ninguna de las cuarenta sondas vio**, dos de
  ellos paradas de release (NU-89: una aplicación con su propio `/livez`
  dejaba de arrancar, ruptura en una minor; NU-90: todo stream SSE moría al
  minuto por `write_timeout`). Están en el registro como NU-89…NU-95, OR-54 y
  OR-55. Y el corolario: **OPS-14**, el control de A6 que debía cazar OR-53,
  medía que el endpoint devolviera 200 sobre un panel ciego. Un control cuyo
  título afirma más de lo que su sonda comprueba pasa para siempre.
- **61 guards en el registro**: los 60 de antes más **`umbrella-migration-guide`** (D14, 2026-11-16; quantum#321): la guía de migración al 2.0 (`docs/planes/guia-migracion-2.0.md`) es lo que `scripts/lib/migration-guide.py` genera de los avisos activos de los tres productos AL PIN; nació porque la guía llevó 23 entradas con 34 avisos desde el 2026-10-23 sin que nada la mirara; `bump-set` la regenera en cada re-pin y `train.sh` la cuenta en `RUTAS_REPIN`. Los 60: los 59 de antes más **`umbrella-catalog-posture`**, la segunda mitad de A11 `S-fin` (con el pin de 1.41.0): la cifra y la tabla por familias de `nucleus/docs/catalog-bench.md` contra `internal/catalogbench`, nota en todo lo no present y un suelo de 36 de 38; y, en el PR de set, `umbrella-quark-extension-posture` sube su suelo de 14 a 22 de 22 (con 14 su fixture dejaba de morder al pin nuevo). Los 59: los 57 más **`umbrella-site-posture`** y **`umbrella-quark-extension-posture`**, la primera mitad (2026-10-06): el banco del sitio corre en la certificación (lo medido = lo registrado, suelo 12 de 12), y la cifra y las cabeceras de `quark/docs/extension-bench.md` contra `internal/extbench`; `umbrella-admin-posture` sube su suelo a 72. Los 57: los 55 más `umbrella-audit-criteria` (A12 `R0`) y `umbrella-generated-pages` (A11 W4). Los 55: los 54 de 1.39.0 más **`umbrella-why-quantum`**, el gate W1 de A11 (2026-10-05, registrado sin esperar al set porque sus fuentes ya están en el pin): cada cifra de `website/docs/why-quantum.md` contra su fuente al pin y citada en su párrafo, ningún otro número en su prosa (tampoco en palabras), y la frase de `what-is-quantum.md` que sustituyó a «not breadth of plugins». **Trampa anunciada para el próximo tren**: al re-pinar nucleus con el catálogo de N1/N4, la tabla de `nucleus add` cablea capacidades del core que no son módulos (3 en el main de hoy) y el guard pone rojo el PR de set hasta reescribir las dos frases del catálogo con lo que publica. Los 54: los 53 de 1.38.0 más **`umbrella-api-posture`**, el gate de A10 (2026-10-05, en el PR de set de 1.39.0): la cifra de `nucleus/docs/api-bench.md` y su tabla por familias contra el catálogo, el starter con `WithOpenAPIDocument` y endpoints tipados, el test del gate y la lane que lo corre con node y `tsc`, y la línea base del documento del starter. Los 53: los 52 de 1.37.0 más
  **`umbrella-fleet-posture`**, el gate de A9 (2026-09-25, en el PR de set
  de 1.38.0 porque sólo al pin nuevo hay qué vigilar): el banco del fleet
  tiene sus 50 controles y ningún hueco sin nota, la cifra que publica
  `orbit/docs/fleet-bench.md` Y su tabla por familias son las que cuenta el
  catálogo (la tabla se retipaba y estuvo tres sesiones rancia), la mitad de
  navegador está en el pin con su violación plantada y el CI de orbit corre
  su driver con `ORBIT_BENCH_BROWSER=required`, y el test del clúster de
  tres agentes está, no se salta, y la lane corre `internal/fleettest`. Los
  guards de postura anclan ahora su `required` al driver que vigilan
  (`admin-posture` al del panel), porque la lane corre dos. Los 52
  anteriores: los 51 de 1.34.0 más
  **`umbrella-quark-posture`**, el gate de A8 (2026-09-20): el banco de quark
  tiene sus 69 controles y ningún ausente sin razón escrita, la cifra que
  publica `quark/docs/enterprise-bench.md` es la que cuenta la tabla, y las
  seis pruebas que el arco añadió a `SharedSuite` siguen corriendo en la lane
  de cada motor — lo único del arco que se mide contra un motor real, porque
  las sondas del banco corren sobre SQLite. El 51º es
  **`umbrella-jobs-posture`**, el gate de A7 (2026-09-19): la cifra que
  publica `nucleus/docs/jobs-bench.md` es la que cuenta la tabla, ningún
  control ausente se queda sin razón escrita, y el CI de nucleus corre DE
  VERDAD la prueba de durabilidad (10 000 jobs, worker muerto a mitad) y la
  cola contra motores reales — un `replace` silencioso ya afirmó una vez haber
  añadido un paso de CI que no estaba. El 50º es
  **`umbrella-admin-posture`**, el gate de A6 (2026-09-18): la cifra que
  publica `orbit/docs/admin-bench.md` es la que cuenta la tabla del banco,
  ningún control ausente se queda sin razón escrita, el instrumento de
  navegador está EN EL PIN y el CI de orbit lo corre con
  `ORBIT_BENCH_BROWSER=required` — sin eso la lane se pone verde cuando el
  navegador falta, que es decir que se midió lo que nadie midió. Los 49
  anteriores eran los de 1.31.0 menos
  `umbrella-quickstart-embeds`, retirado al salir los ejemplos del árbol
  (2026-09-12): resolvía fences `file=` contra `nucleus/examples/showcase_demo`
  y ya no hay árbol contra el que resolver. Lo que comprueba ahora que los
  listados del quickstart sean lo que el scaffold escribe es
  `scripts/ci/check_quickstart_listings.sh`, dentro de la lane que genera el
  proyecto — comparación más fuerte que la anterior, pero en lane, no en el
  registro. Y más **`umbrella-release-assets`**, registrado el 2026-09-15 con
  su fixture: la release de cada tag que el set pina publica DE VERDAD su
  `checksums.txt` firmado (los otros 48 leen el árbol, y un release que falla
  al firmar salía verde — nucleus v1.26.0). Es el único guard que pregunta a
  la red, así que la lane le da `GH_TOKEN`; sin poder preguntar, FALLA.
  `umbrella-auth-posture` (A5) sigue.
- **Cadencia**: set semanal (QADR-0008); un corte fuera de cadencia lleva la
  razón escrita en `status:` de `versions.yaml`.
- **Reglas que ya se decidieron (no reabrir sin motivo nuevo)**:
  - Un `!`/BREAKING CHANGE decide el major de la suite entera (QADR-0002);
    un movimiento de empaquetado con error guiado es minor (ADR-032 de
    nucleus). Nunca se repara con Release-As.
  - **Lo rompiente se acumula en UN major al cierre de A12 (QADR-0010).**
    Hasta entonces se entrega la forma nueva junto a la vieja y se depreca la
    vieja con retirada EN ese major. Un arco que no pueda por adición PARA y
    lo dice, en vez de cortar.
  - El `require` de un hermano es un SUELO (MVS resuelve al máximo); el
    manifest-guard AVISA por los suelos y FALLA por los pines CRUZADOS de
    orbit → `align_set.sh` de orbit tras cortar quark/nucleus (el tren lo
    hace desde 1.28.0). Los suelos módulo→raíz suben como PRIMER commit de
    cada corte (`sube_suelos` en `train.sh`).
  - **Excepción del suelo, aprendida en 1.30.0**: un módulo que SALE del
    módulo raíz no puede llevarlo por detrás —cualquier tag de raíz que aún
    lo contenga deja su paquete provisto por dos módulos y Go se planta con
    `ambiguous import`—, así que nombra el tag que el corte crea. El CI lo
    resuelve con `replace` VERSIONADO en el go.work
    (`quark/scripts/ci/link_workspace.sh`), no con `go work init` a secas.
  - **cosign se queda en la línea v3 del instalador** (cosign v2.x) en los
    cuatro repos, con ignore de Dependabot por nombre y tipo. Su v4 trae
    cosign v3, que cambió `sign-blob`, y eso publicó nucleus v1.26.0 con cero
    activos sin que ningún guard se pusiera rojo.
  - Voz de producto en inglés — código, docs, commits y títulos de PR (guards
    `nucleus/quark/orbit-pr-title-english`): QADR-0009. El paraguas y los
    CLAUDE.md siguen en español.
  - Todo PR de docs de release, guards o baselines entra ANTES del tag.
  - Las deudas de doc por minor (RT-9) se pagan EN la rama del release PR;
    el tren corre el esqueleto de quark solo (`quark-doc-debt.sh`) y escribe
    la sección de una release de alineación de orbit
    (`orbit-align-notes.sh`); las de nucleus (sección + snapshot) siguen
    siendo un PR `docs(release)` antes del tren.
  - El squash de un PR lleva título y cuerpo controlados (`merge-group.sh`):
    un «Palabra: texto» en el cuerpo deja a release-please sin ver el feat, y
    **en squash-only el título del PR ES el commit que llega a main** — el
    tren lo aprendió perdiendo un `fix(deps)` y doce tags de módulo.
- **Dónde está cada cosa**: contrato de sesión y troceado → `docs/planes/`;
  trampas del tren → `scripts/train/README.md` (índice «Trampas
  transversales» + una sección por tren); decisiones → `docs/adr/` y los ADR
  de cada pilar; historia de sesiones anteriores al 2026-09-03 →
  `docs/handoff/sesiones-2026-07-12_a_2026-09-02.md` (grep, no cargar);
  memoria de la sesión de Claude → `~/.claude/projects/.../memory/`.
- **Pendientes con destinatario**: §5.

### Sesión 2026-11-17/18 — **F1-a de la segunda generación: el inventario hereda/tira y las 23 preguntas respondidas**

- **Arranque**: `/next-session auto`; foco propuesto y confirmado: F1-a, el
  inventario. Todo el trabajo está en el repositorio nuevo,
  `the-quantum-platform/quantum`, PR 1 (rama `plan/f1-inventory` →
  `design/f1-foundations`), sin fusionar al cierre.
- **Método**: un inventario por pilar sobre el pin de 1.45.0, en sólo
  lectura, y un revisor adversarial por inventario que reprodujo los
  comandos y corrigió el fichero (cada uno termina en una sección
  `Review`). Sin ejecutar tests, bancos ni builds de la generación 1.
- **Resultado** (`docs/plan/inventory/` del repositorio nuevo): casi nada
  es copia directa salvo en quark — quark 14 / 30 / 5 (copia / con cambio
  de forma / se tira), nucleus 5 / 44 / 19 en la raíz y 0 / 14 / 5 en los
  otros módulos, orbit 2 / 41 / 16 más los 26 paquetes del fleet con
  cambio de forma. La condición de reapertura de QADR-0011 (que la copia
  equivalga a una migración) no se cumple. `nucleus.Part` cubre 3 de 19
  enganches y al prototipo de nucleus le faltan 28 comportamientos, varios
  de seguridad.
- **Las 23 preguntas, respondidas una a una por el propietario el
  2026-11-18.** Las que son ADR nuevo: ADR-0012 (registro explícito: nada
  se registra desde `init()`), ADR-0013 (el RBAC de nucleus responde por
  recurso × acción, permisos en código, roles asignados en caliente),
  ADR-0014 (todo lo de datos es de quark; `nucleus/data` es sólo un
  adaptador y nucleus no tiene clave `database`), ADR-0015 (orbit es
  opcional entero y no se parte en módulos por peso; el fleet entra en la
  2.0.0 tras el panel) y las enmiendas de cifras de ADR-0002 y ADR-0003
  (22, 166 y 66 paquetes de terceros). El resto: quark sin terceros (sin
  tags `validate:`, singleflight propio, sin codegen), `quark/otel`
  anidado, una sola CLI `quantum`, cuatro motores en la alfa y seis en la
  beta, migraciones por módulo en el migrador de quark, tablas propias
  como modelos Quark, sin plugins ejecutables, un módulo de Redis, auth
  partido en verificación y cuentas, validador de seis reglas, la lista de
  comportamientos por entorno se queda en tres, SPA rehecha.
- **Dos respuestas fueron un principio y no una opción** (datos → quark;
  orbit opcional entero): se registraron como ADR y se enseñó la
  redacción al propietario.
- **Lo siguiente**: fusionar el PR 1; F1-b (la primera hora medida sobre
  la generación 1) y F1-c (API pública en papel), con seis encargos
  anotados en `inventory/README.md` (tag `validate:` inerte, tamaño de
  cada área de quark y dialectos, `dumpdata`/`loaddata`, nombres de los
  módulos de Redis y auth, peso de AG Grid). El prototipo aún no cumple
  ADR-0012…0014.
- **F1-b hecha el mismo 2026-11-18** (PR 2 del repositorio nuevo, apilado
  sobre el 1; `docs/plan/first-hour/`): el recorrido del recién llegado
  sobre 1.45.0 en once pasos, como script con las ediciones a mano en
  parches. 77,2 s en frío y 27,9 s en caliente (M4 Pro, SQLite), 21
  comandos y 20 líneas a mano; la aplicación resultante enlaza 498
  paquetes. Diez tropiezos anotados (dos layouts, dos accesos a datos y
  dos mecanismos de migración en un mismo proyecto; añadir un campo son 16
  líneas a mano; el panel no se entera del modelo nuevo). Los objetivos
  de F5 los aceptó el propietario el mismo día. Siguiente: F1-c.
- **F1-c hecha el 2026-11-18/19** (PR 3 del repositorio nuevo, apilado
  sobre el 2; `docs/plan/api/` e `internal/paper/`): la API pública en
  papel de quark, nucleus, las capacidades, orbit y la CLI única, más el
  árbol de documentación, con 53 paquetes de declaraciones Go vacías que
  pasan `go vet`. Cinco papeles en paralelo, una revisión adversarial de
  coherencia, las 27 preguntas de diseño y los nombres públicos
  respondidos uno a uno, y una pasada que aplicó las respuestas. Lo que
  cambió el diseño: la declaración de modelo es `data.Model[T](opciones)`
  en `module.go` y la leen el CRUD y el panel; `main.go` es una lista de
  módulos (`data.Module(driver)`); **el entorno se elige al arrancar
  (`--env` o `QUANTUM_ENV`) y `main.go` declara qué fichero corresponde a
  cada uno** (respuesta del propietario fuera de las opciones: ningún
  fichero se lee por su nombre); la CLI compila y ejecuta el binario de la
  aplicación; un comodín único de permisos; el validador corre también al
  escribir; auth en dos módulos; orbit con un solo `go.mod`; sin
  proveedor de secretos de AWS. Enmendados ADR-0003, 0005, 0007, 0011,
  0012, 0013 y 0014. Medido: los dialectos no se mueven del paquete raíz
  de quark (el enlazador quita los no usados si el driver devuelve su
  constructor) y AG Grid es el 42 % del JavaScript del panel (tabla
  propia). La primera hora sobre el papel: 15 comandos y 2 líneas por
  campo, sin margen. El 2026-11-19 el propietario aceptó las cuatro
  enmiendas de ADR (0004, 0006, 0009 y la segunda mitad de 0011) y
  decidió los nueve puntos surgidos al aplicar (README §3.3 de
  `docs/plan/api/`): siete como estaban; `--env` gana a `QUANTUM_ENV`;
  `data.Module` acepta el driver y después las opciones de `data.Open`.
  F1-c no deja nada pendiente del propietario.
- **F1-d hecha el 2026-11-19** (PR 4 del repositorio nuevo, apilado
  sobre el 3): `docs/plan/sessions/` con 125 sesiones, cada una con lo
  que deja, su precondición y un comando de comprobación —F2 10, quark
  18, nucleus 16, capacidades 33, orbit 26, CLI y starter 10,
  documentación 12—, y un README con el orden entre capas, trece reglas
  comunes y las decisiones del propietario ordenadas por cuándo hacen
  falta (ninguna decidida; doce antes de F2). Ningún comando de
  comprobación se ha ejecutado: el código no existe. Hallazgos: CI no
  puede bloquear merges (repositorio privado en plan Free); no hay rama
  `main` en origin; el camino de la primera hora no funciona tal como
  está escrito el scaffold (falta el autenticador de API key, la fuente
  de roles de la sesión y la configuración de accounts: decisión C-A2);
  faltan por listar los proveedores distintos de Redis.
- **Las doce decisiones previas a F2, respondidas una a una el
  2026-11-19** (todas la opción recomendada): el panel arranca en
  «panel-ready» y la CLI en la puerta del panel; bancos y guards donde
  propone el plan; fusionar la pila de F1 y renombrar a `main`; privado
  y gratuito, CI que informa; `go 1.26.0` sin `toolchain`; prototipo y
  spike fuera, tras una etiqueta; CLI de mentira (`version`); squash;
  firma con par de claves hasta publicar y sin claves después, seis
  plataformas; cortar `v2.0.0-alpha.0` al final de F2; sin Node en F2;
  `x/mod` sólo en `internal/guard`. Quedan abiertas las de capas
  posteriores (`sessions/README.md` §4).
- **F1 fusionada el 2026-11-19 por la sesión, con el sí del
  propietario**: PR 1…4 con squash, en orden, y `design/f1-foundations`
  renombrada a `main` (cuatro commits, uno por sesión de F1; ramas de F1
  borradas). Trampa: `--delete-branch` en el PR 1 cerró el PR 2, cuya
  base era esa rama; se restauró la rama, se reabrió y se reapuntó. Para
  el resto: reapuntar la base, `git merge -s ours origin/<base>` en la
  rama del PR (tras comprobar que el árbol de la base es el de la rama
  anterior) y fusionar sin borrar ramas hasta el final.
- **F2-a hecha el 2026-11-19** (PR 5 del repositorio nuevo, sin
  fusionar): cuatro módulos vacíos (`quark/`, `nucleus/`, `orbit/`,
  `cmd/quantum/` con una CLI que sólo dice su versión), `go.work` sólo
  con `use`, `go 1.26.0` sin `toolchain`, prototipo y spike retirados
  tras la etiqueta `prototype-2026-11-17`, y `CONTRIBUTING.md`. La
  comprobación (`go vet work && go test work` y el `go vet` del papel)
  pasa en esta máquina. PR 5 fusionado.
- **F2-b hecha el 2026-11-19** (PR 6): `scripts/check.sh` (gofmt, vet y
  tests del workspace, vet del papel) y `.github/workflows/ci.yml`, que
  ejecuta sólo ese script en Linux, en go 1.26.0 y en stable (1.27.4 ese
  día), con `GOTOOLCHAIN=local`, acciones fijadas por commit y permisos
  de sólo lectura. Primera ejecución del CI del repositorio: verde en
  los dos trabajos, unos 40 s cada uno. PR 6 fusionado.
- **F2-c hecha el 2026-11-19** (PR 7): `scripts/lanes/quark-alone.sh`
  (quark compila, pasa vet y tests con `GOWORK=off` y `GOPROXY=off`; su
  `go.mod` sin `require` ni `replace`; nada enlazado fuera de la
  biblioteca estándar y de quark), cuatro fixtures que el carril debe
  rechazar y el trabajo `quark alone` del CI. Trampa: dentro de `if` y
  de `$( )` bash apaga `set -e`; la autoprueba lo cazó (tres fixtures
  pasaban) y cada fixture corre ahora en un proceso nuevo. PR 7
  fusionado.
- **F2-d hecha el 2026-11-19** (PR 8): `internal/guard`, módulo de
  herramientas fuera del workspace (sólo requiere `golang.org/x/mod`),
  con `guard graph` y la tabla `modules.rules` (23 líneas: qué módulos
  y qué terceros puede requerir cada módulo). Rechaza un módulo sin
  línea, un `require` no permitido (directo o indirecto), un `replace`,
  una ruta sin `/v2`. Quince árboles que debe rechazar y tres que debe
  admitir; la tabla se comprueba contra sí misma y contra los ADR.
  Donde el papel no da la ruta exacta de un tercero, y en orbit y la
  CLI, la línea dice `?` y la sesión que añada el primer requisito la
  declara. Sin línea: drivers y módulos anidados de quark y proveedores
  distintos de Redis. PR 8 fusionado.
- **F2-e hecha el 2026-11-19** (PR 9): `guard source`, dos reglas. Sin
  `func init()` ni imports en blanco (salvo `embed`) fuera de tests en
  los módulos publicados (ADR-0012); ninguna palabra con letra o signo
  del español en ficheros versionados. Excepciones con motivo en
  `internal/guard/source.allow`; ninguna. La regla cazó una cita en
  español en el inventario. Trampas de la sesión: un `python3 - <<EOF`
  con error de sintaxis no detuvo la cadena y se abrió el PR sin parte
  del cambio; `comando | tail` tapa el código de salida, así que se
  empujó con la comprobación en rojo (corregido antes del CI); y el
  canal de herramientas convierte los escapes `\uXXXX` de un heredoc
  en caracteres reales. PR 9 fusionado.
- **F2-f hecha el 2026-11-19** (PR 10): `guard title` y el flujo
  `pr-title`, que comprueba el título del PR al abrirlo, editarlo o
  actualizarlo y el asunto del commit en cada push a `main`. Tipos:
  feat, fix, docs, test, refactor, perf, build, ci, chore, revert. Los
  commits internos de una rama no se comprueban (squash). PR 10
  fusionado.
- **F2-g hecha el 2026-11-19** (PR 11): `guard version` (todos los
  `require` entre módulos del repositorio nombran la misma versión, con
  la forma `v2.x.y` o `-alpha.N`/`-beta.N`/`-rc.N`), `guard set-version
  <v>` y `guard tags <v>` (una etiqueta por módulo publicado). Hoy
  ningún módulo requiere a otro, así que la regla no compara nada sobre
  el árbol real; sus tests usan árboles con requisitos. PR 11
  fusionado.
- **F2-h hecha el 2026-11-19** (PR 12): `guard proxy <v> <dir>` y
  `scripts/release/rehearse.sh <v>`, con su trabajo de CI. Desde un
  directorio vacío, sin workspace y con la caché de módulos vacía,
  `go install …/cmd/quantum/v2@<v>` instala la CLI y un módulo vacío
  requiere todos los módulos de biblioteca. Corre sobre el árbol real y
  sobre `testdata/chain`, donde la CLI requiere nucleus y nucleus
  requiere quark. **Resuelve lo que el ADR-0001 dejó al esqueleto**: los
  módulos que se requieren entre sí se resuelven sin `replace` y sin
  `go.sum` para sus hermanos; con un `replace` en el `go.mod` de la CLI,
  `go install` la rechaza (probado a mano). No ejercita `GOPRIVATE` ni
  credenciales. PR 12 fusionado.
- **F2-j hecha el 2026-11-19** (PR 13): `guard actions` (acciones de
  los flujos fijadas por commit; todos los módulos listados en
  `.github/dependabot.yml`), dependabot semanal con un PR agrupado por
  ecosistema, y `scripts/lanes/vuln.sh` con su trabajo de CI
  (govulncheck v1.10.0 en cada módulo salvo `internal/paper`, con Go
  estable). En el CI, con go1.27.4: sin hallazgos. En local, con
  go1.26.0 —el mínimo declarado—, el carril falla por fallos de la
  biblioteca estándar corregidos en parches posteriores de 1.26, uno
  alcanzable desde el guard. Sin lista de excepciones todavía. PR 13
  fusionado.
- **F2-i escrita el 2026-11-19** (PR 14), **flujo sin ejecutar**:
  `.github/workflows/release.yml` (manual, desde `main`),
  `scripts/release/assets.sh` (seis binarios con la versión sellada y
  `SHA256SUMS`), `scripts/release/sign.sh` (cosign 3.1.4 con par de
  claves, verificado al momento contra la pública), `rehearse.sh
  --assets` y `RELEASING.md`. Medido con la red bloqueada: con
  `signing-config.none.json` cosign firma sin contactar con nada; sin
  ese fichero, cosign 3 baja la configuración pública y subiría la
  firma al registro (la opción `--tlog-upload` ya no existe). Falta del
  propietario: `GITHUB_TOKEN="$(gh auth token)" cosign generate-key-pair
  github://the-quantum-platform/quantum`, subir `cosign.pub` como
  `scripts/release/cosign.pub` y lanzar `gh workflow run release -f
  version=v2.0.0-alpha.0`. Context7 no respondió (clave inválida): la
  documentación de cosign se leyó de su repositorio con `gh api`.
- **F2 cerrada el 2026-11-19**: el propietario creó el par de claves
  (el comando se lanzó tres veces y cada vez sustituyó los secretos; la
  clave pública del repositorio es la del tercer par, y `cosign
  generate-key-pair github://…` PIDE contraseña, no la genera). PR 14
  fusionado; el flujo `release` corrió una vez, verde al primer
  intento, y publicó `v2.0.0-alpha.0`: cuatro etiquetas sobre el mismo
  commit y una prepublicación con seis binarios, `SHA256SUMS`, su firma
  y la clave pública. Verificado desde una descarga: la firma verifica
  con la red bloqueada, las seis sumas casan y el binario responde
  `quantum v2.0.0-alpha.0`. PR 15 (README y cierre de F2
  en el plan) fusionado.
- **F4-1 (PR 16)**: `website/`, `bash scripts/docs/check.sh`; sin
  publicar. Abierto: notas, canal de `SECURITY.md`, «Calm teal».
- **Quark, 2026-11-20** (decisiones en PR 17: A1 b, A3 b, A7 a, A8 b,
  A4 a, A5 b, A6 b). Q1 (PR 18): `quarkdriver`, `P` sobre
  `./quark/`. Q2 (PR 19): paquete raíz, `go.mod` sin `require`;
  **`go.work` lleva `replace <ruta> <versión> => ./dir`** por hermano
  requerido; árbol en `v2.0.0-alpha.1`. Q2b (PR 20): `quark/internal/tests`,
  3 tests perdidos (`quark-q2b-lost.md`). Q3 (PR 21): `Register(namespace, …)`. Q4 (PR 22): drivers,
  carril. Q5 (PR 23): kit `drivertest`.
  Q6 (PR 25): `quark/internal/enginesuite`.
  Q7 (PR 26): `Classify` por cliente, `WithValidator`,
  `ObserveQuery(ctx, …)`. Q8 (PR 27) y Q8b (PR 29, 2026-11-22): los seis
  DEP y `CountEstimate`; un solo `Upsert`. Q9 (PR 30). Q10/Q10b (PR 31, 32): el plan. Q11 (PR 33): `migrate`, `seed`, `Tx.Exec`. Q12 (PR 34): tenencia, `quarktenant`. Q13 (PR 35): `quark/otel`, `quark/cache/redis`; Redis en el carril. Q14 (PR 36, 2026-11-24): el banco de capacidades en `quark/internal/tests/enterprisebench`, 68 controles (49/16/3; gen1 48/17/4 de 69), suelo de A5 (b) en `testdata/gen1-floor.txt` con `TestEnterpriseBenchFloor`, job `gate` en `ci.yml`; `LIKE-09` queda por debajo del suelo (SQL Server y Oracle semanales) como excepción anotada con `below` (A17). El CI del PR 36 NO HA CORRIDO: GitHub no arranca jobs por la facturación de la cuenta (cuota mensual del plan gratuito agotada; Carlos decidió el 2026-11-24 no pagar y ESPERAR AL 2026-12-01; hasta entonces se construye en ramas apiladas, sin fusionar; el día 1, relanzar la pila en orden y fusionar sólo en verde). Q15 (PR 37, 2026-11-24, apilado sobre el 36): el banco de extensión en `quark/internal/tests/extbench`, 18 controles (11/6/1; gen1 22/22), familia de drivers medida sobre `internal/drivertemplate`, suelo propio y registro `testdata/extension-points.txt` (56 tipos, 110 miembros, sin generador, `TestExtensionPointsFrozen`); fixtures en el módulo no publicado `quark/internal/integrations` (`example.com/integrations`, `GOWORK=off`, sin `withnucleus`); los drivers de servidor corren la mitad `contract` del kit sin motor. Quitados con decisión: `CON-08`, `DRV-01`, `INT-05`, `INT-06`. Bajo el suelo por A11 (2): `DRV-04`, `DRV-07`. `INT-01…04` DECIDIDOS (A18, 2026-11-24: parciales como excepción anotada hasta que F4-2 escriba `with-a-router` y su prueba). `CON-01` DECIDIDO (A19, 2026-11-24: ausente como excepción anotada hasta que F4-3 escriba la página de los puntos de extensión, sujeta por una prueba al registro). Nada del PR 37 espera ya a Carlos. Q16 (PR 38, 2026-11-25, apilado sobre el 37): el módulo no publicado `quark/benchmarks` con tres bancos — la comparación con `database/sql` a mano en SQLite (sin cifras registradas), el banco de motores `engines/` (nueve controles en PostgreSQL 16 y MySQL 8.4, `run.sh`, `RECORD.md` escrito desde el catálogo, workflow `engine-bench` aparte de `ci.yml`) y el banco de consultas `querybench/` (60 de 60 tipadas; gen1 58: v2 niega el GROUP BY sin proyección); sin GORM/ent/sqlc (A4 (a)). Medido dos veces con Docker en local: las asignaciones de ocho controles son las de gen1 y `PG-01` baja de 79 a 73; **los ratios de tiempo siguen siendo los de gen1 y NO están re-medidos**: se registran desde la máquina de referencia (el runner), que no corre hasta el 2026-12-01; las primeras corridas de `engine-bench` los re-registran (y `referenceCPUs`). No portados: `benchmarks/stress` y `PROFILING.md`. **A20 decidida y construida el 2026-11-25** (en el mismo PR 38): un tipo de proyección NO se registra; una lectura con `FromTable` o `FromCTE` corre sobre un tipo no registrado, sin ellos sigue siendo `ErrModelNotRegistered` y toda escritura también. **A21 decidida y construida el 2026-11-26** (mismo PR): el banco de motores se corre con `run.sh` en local cuando convenga (afirma asignaciones, informa ratios) y el workflow `engine-bench` arranca SÓLO a mano (`workflow_dispatch`); es la máquina de referencia y la primera corrida manual tras el 2026-12-01 re-registra los ratios. **PR 36, 37 y 38 FUSIONADOS el 2026-12-01** (cuota repuesta; el 36 verde a la primera; en el 37 y el 38 un job cada uno terminó con código 143 a mitad de tests sin prueba en rojo —`engines (oracle)` y `check (go 1.26.0)`— y pasó al relanzarlo; causa no determinada, mirar si se repite). **`engine-bench` corrió a mano cinco veces sobre `main` el 2026-12-01** (runs 46703497939, 46705348929, 46706048469, 46706664531, 46707270918; nueve controles en verde en cada una; unos 3,5 min de runner cada una y en SERIE: el grupo de concurrencia cancela la anterior). El runner repartió tres modelos de CPU: AMD EPYC 7763 tres veces, Intel Xeon 6973P-C una, Intel Xeon 6975P-C una (no es modelo del registro: informa y no afirma tiempo). **Re-registrado en el PR 40 sólo lo que cinco corridas sostienen** (decisión de Carlos del 2026-12-01): los controles de varias filas (`PG-03`…`PG-06`, `MY-03`) varían un 5 % como mucho y llevan la mediana de las cinco (1,29 / 1,20 / 1,09 / 1,08 / 1,08); los de una sola fila (`PG-01`, `PG-02`, `MY-01`, `MY-02`) varían del 16 % al 51 % con el modelo, así que van por modelo de CPU: el EPYC 7763 con la mediana de sus tres corridas de v2 (PG-01 1,24/1,31; PG-02 1,19/1,24; MY-01 1,36/2,50; MY-02 1,39/0,75) y los otros cuatro modelos con la cifra de gen1, marcada «first generation» en `RECORD.md`; `referenceCPUs` sin cambios; el párrafo de procedencia de `cases_test.go` ya dice lo que hay. **A deber**: tres corridas de v2 en cada uno de los otros cuatro modelos y en el Xeon 6975P-C (el modelo lo reparte el runner; no perseguirlo, apuntarlo cuando salga en una corrida que se lance por otra razón). **Encontrado y sin mirar**: `PG-03` mide 1,29 donde gen1 registró 1,17, en los tres modelos y con las mismas asignaciones; no se sabe si se movió Quark o la línea base. **PR 40 FUSIONADO el 2026-12-03** (`main` en `1029303`, nueve checks en verde, rama borrada); **primera corrida contra el registro nuevo el 2026-12-03** (run 47131199799, `main` en `1029303`): verde, y le tocó el **AMD EPYC 9V74**, modelo de referencia que v2 no había visto (cifras de gen1). Ratios: PG-01 1,46/1,53 (registrado para ese modelo 1,26/1,29: +16 % y +19 %, al borde del 20 % de deriva); PG-02 1,32/1,47; **PG-03 1,19**; PG-04 1,20; PG-05 1,11; PG-06 1,10; MY-01 1,50/3,14; MY-02 1,73/0,82; MY-03 1,13. **Esto corrige lo de `PG-03`**: en el 9V74 mide 1,19, no 1,29, así que también depende del modelo y el 1,29 registrado puede no ser una regresión frente a gen1 (cuyo 1,17 era mediana entre cinco modelos). La nota de `cases_test.go` y la del plan dicen «en los tres modelos», que sigue siendo cierto pero incompleto: corregirlas en el PR de Q17 (sin PR propio), y valorar pasar `PG-03` a registro por modelo. Va una corrida de v2 en el 9V74 de las tres que hacen registro. **F3-Q17 HECHA el 2026-12-03** (rama `feat/quark-q17`; lleva además la nota de `PG-03` corregida). **A22 decidida por Carlos antes de escribir código, enmienda A6 (b)**: las interfaces NO se exportan y `quarkdriver` no gana ningún nombre (los dialectos viven en el paquete raíz, así que el enlazado no necesita nombre público; exportar después no rompe nada). Construido: `quark/batch_dialect.go` con cinco interfaces del raíz (`bindLimiter`, `batchKeyInserter`, `rowKeyInserter`, `rowByRowBatcher`, `batchUpserter`) implementadas por los dialectos; `Query[T]` se queda con lo que necesita el modelo (argumentos y claves); el raíz ya no nombra motor en los caminos por lotes. Medido en un programa sólo-SQLite que llama a `CreateBatch` y `UpsertBatch`: símbolos con nombre de otro motor 29 168 → 7 488 bytes (los 21 680 de lotes a cero, y se pagaban POR MODELO por ser métodos genéricos); `TestLinkSQLiteOnly` ahora llama a los dos y tiene techo de 8 192 bytes. Comprobado en local: `scripts/check.sh`, carril de SQL Server en Docker (`mcr.microsoft.com/mssql/server:2022-latest` con `--platform linux/amd64`, puerto 11433, Redis en 16379; pasa con las pruebas de lotes) y `run.sh` del banco de motores (nueve controles; `MY-03` 11 999 asignaciones contra 12 031 en `main` el mismo día: el desvío del registro 11 954 es ruido de la medida). **Oracle NO corre en local**: `engines-weekly` no se dispara con un cambio fuera de los dos drivers, lanzado a mano sobre la rama (run 47183313371): **SQL Server y Oracle en VERDE**. Sin mover, a propósito: las formas de una sola fila siguen eligiendo por `Dialect.Name()` (`Create`, `Upsert` por fila, la guarda de inquilino). **PR 41 FUSIONADO el 2026-12-09** (`main` en `eca44c4`, once checks en verde, rama borrada); **F3-Q18 HECHA el 2026-12-09** (`quark/gate.sh`, seis pasos; `bash quark/gate.sh postgres mysql mariadb` es la puerta de la capa y la corre el job `engines` del CI; `pending.txt` sin nombres; verde en local sobre SQLite y sobre los tres motores en Docker); **A23 DECIDIDA por Carlos el 2026-12-11: según la recomendación** (alias de tipos públicos se escriben en el papel como alias; alias de tipos internos los lee la prueba de conformidad como su destino; los tres se quedan alias); el primer CI del PR pasó entero (run 48410669943) con el job `engines` en 35 min frente a 18 (límite subido a 50); **PR 42 FUSIONADO el 2026-12-11** (`main` en `1f0e017`; lleva además la subida de `golang.org/x/net` a v0.64.0 en las fixtures por GO-2026-7051, que puso rojo el carril de vulnerabilidades con la rama abierta); **la puerta de Quark está VERDE en `main`** (run 48836138941 sobre `1f0e017`, los ocho jobs; el job `engines` corre `quark/gate.sh postgres mysql mariadb`): la condición para F3-N1 está cumplida; tras la fusión, la puerta de Quark debe quedar verde en `main` antes de la primera sesión de nucleus (F3-N1). **F3-N1 HECHA y FUSIONADA el 2026-12-12** (PR 44, `main` en `8e2cada`, nueve checks en verde): el cargador de configuración de nucleus (`config.go` con 39 claves, `env.go`, `internal/conf`, `internal/depcheck`; sólo requiere `go.yaml.in/yaml/v3`); sus dos preguntas, respondidas por Carlos según la recomendación (`WithEnviron([]string)`; `Secret` con `MarshalText` y `LogValue`). **F3-N2 y F3-N3 FUSIONADAS el 2026-12-12** (PR 45 y 46, `main` en `619af97`, nueve checks en verde cada uno): aplicación, ciclo de vida y router; y la pila por defecto con sus entradas de seguridad. Decidido por Carlos en N3: el timeout de ruta es un plazo en el contexto, no un corte; y un `Timeout` propio de la ruta mayor que `server.write_timeout` mueve el plazo de escritura de esa ruta (timeout + 5 s). **F3-N4 FUSIONADA el 2026-12-12** (PR 47, `main` en `5f0a591`, nueve checks en verde): real-ip, CORS, línea por petición, redacción y gzip; decidido por Carlos: `RemoteAddr` se queda como el peer. **F3-N5 HECHA el 2026-12-12** (PR 48, rama `feat/nucleus-n5`, SIN FUSIONAR): el validador (`nucleus/internal/rules`, `nucleus/validate.go`), conectado al binder y a las secciones de configuración. **Una pregunta planteada a Carlos, sin respuesta al cierre**: bajo `required`, ¿un puntero no nulo cumple apunte a lo que apunte (construido y recomendado) o se mira también el valor apuntado (§8.1 al pie de la letra)? Según responda, corregir la frase del papel o el código. Siguiente: **F3-N6** (binding y endpoints tipados); en paralelo puede empezar **F4-2** (documentación de Quark en Docusaurus). A2 bloquea N14/N15 y A4 N16. Este fichero pesa más de 70 000 bytes: `check_handoff_size.sh` falla desde antes de esta sesión; toca archivar. Abiertos sin tocar: PR 24 y PR 43 de Dependabot. **A9…A21 decididas** (`quark.md` §A; A16, 2026-11-24: `redis.Store.Close()` se queda; A17, 2026-11-24: un control puede quedar bajo su suelo si una decisión del propietario lo explica). La sesión de F0 (2026-11-17), en `docs/handoff/sesion-2026-11-17-f0-segunda-generacion.md`. Pendientes del papel: 6. Cabos sueltos, en A10, para F3-Q18. El 2.0, sin fecha mínima. **Decidido por Carlos el 2026-12-13: «presente basta»** (bajo `required` un puntero no nulo cumple apunte a lo que apunte; §8.1 del papel corregido en el mismo PR, commit `a4cb481`). El primer CI del PR 48 salió rojo en los dos `check` por el guard de idioma (letras del test que leyó como español; cambiadas); el segundo CI corre sobre `a4cb481`. Falta el sí de Carlos para fusionar. **Carlos dio el sí para fusionar el 48 y seguir (2026-12-13). F3-N6 HECHA el 2026-12-13** (rama `feat/nucleus-n6`, commit `3efff3d`, empujada, apilada sobre la del 48; su PR se abre contra `main` al fusionar el 48): el binder completo de §4.2, `Context` con `Route`/`Logger`, `RouteOf`/`RequestIDFrom`/`PrincipalFrom`, `Key`, `Attr`, `Version`, `HandleType`, `NoContent`, la lista de estados por ruta; comprobado en local (`-race`, `check.sh`, `FuzzBinder` 30 s, cobertura 97,7 %). **Una pregunta a Carlos antes de fusionar N6**: un campo del cuerpo con tipo JSON equivocado se responde 400 con campo y posición (construido) o como campo del 422. Siguiente: F3-N7. **PR 48 FUSIONADO el 2026-12-13** (`main` en `9cf203d`, nueve checks en verde, rama borrada). **F3-N6 es el PR 49** (rebasada sobre `main`, commit `b0a9d2c`, sin fusionar; falta su CI, la respuesta de Carlos a la pregunta del 400/422 y su sí). **CUOTA DE ACTIONS AGOTADA el 2026-12-13**: el primer CI del PR 49 falló sólo en `check (go stable)` por un test que fijaba texto del decodificador JSON (corregido en `f400236`); el segundo CI no arrancó ningún job («recent account payments have failed or your spending limit needs to be increased»). Regla vigente (2026-11-24): no se paga, se espera al día 1 (2027-01-01), se construye apilado sin fusionar y se relanza el CI entonces, en orden. El PR 49 queda sin CI válido sobre `f400236`. **F3-N7 HECHA el 2026-12-14** (PR 50, rama `feat/nucleus-n7`, APILADO sobre el 49, sin fusionar y sin CI: cuota de Actions agotada hasta el 2027-01-01; al volver, relanzar 49 y luego 50, fusionar en verde y en orden): permisos y roles declarados por los modulos, `Permit`, `Authorizer`, `Context.Can`/`Check`, cadena de autenticadores (`WithAuthenticator`, `WithAuthenticatorOrder`, `Scheme`, `Under`), fichero de denegacion y `nucleus/openapi` (solo tipos); en local (go 1.26.0) vet, tests con -race, `scripts/check.sh` y guards pasan; fuzz 30 s sin fallo. **N7 DECIDIDA por Carlos el 2026-12-14**: `WithStackEntry` NO puede sustituir `authenticate` ni `authorize` (construido en el PR 50, papel §4.6). **N6 DECIDIDA por Carlos el 2026-12-14**: el tipo JSON equivocado se queda en 400 (anotado en el PR 49; el 50 rebasado encima). **F3-N8 HECHA el 2026-12-14** (PR 51, rama `feat/nucleus-n8`, apilado sobre el 50; pila 49 -> 50 -> 51 sin fusionar y sin CI hasta el 2027-01-01): partes compuestas por nombre desde `Module.Use`, `Installer` (hooks de arranque y parada, tareas de fondo, `Describe`), `Provide`/`Resolve`/`Lookup`, secciones de partes y de `Module.Config`, `Replace`, y la parte de prueba `nucleus/internal/parttest/mail`; `Handler` ejecuta ya los hooks de arranque y `Close` la parada; en local (go 1.26.0) todo pasa, cobertura 98,0 %. **N8 DECIDIDA por Carlos el 2026-12-16**: la parte cuyo hook de arranque falla NO se para (se paran en orden inverso las que arrancaron del todo). **F3-N9 HECHA el 2026-12-16** (PR 52, rama `feat/nucleus-n9`, apilado sobre el 51; pila 49 -> 50 -> 51 -> 52 sin fusionar y sin CI hasta el 2027-01-01): llamadas del `Installer` en el camino de la peticion (`Routes`, `RoutesFor`, `Middleware`, `Authenticator`, `MapError`, `ProblemWriter`, `Permissions`, `PermissionsFor`, `Grant`, `Authorizer`, `Ready`) y readiness (todos los checks en cada peticion, a la vez, con `probes.timeout`; `App.Readiness`); en local (go 1.26.0) todo pasa, cobertura 97,9 %. **F3-N10 HECHA el 2026-12-16** (PR 53, rama `feat/nucleus-n10`, apilado sobre el 52; pila 49 -> 50 -> 51 -> 52 -> 53 sin fusionar y sin CI hasta el 2027-01-01): observacion (`nucleus/observe.go`, `nucleus/internal/trace`): contexto de traza por peticion (`traceparent`/`tracestate`), una operacion `http` por peticion, evento `error` en un 5xx con error y en un panico recuperado, exportadores (`Installer.Export`, sus hooks de parada van los ultimos), suscripciones que no bloquean, `trace_id` en los logs; en local (go 1.26.0) vet, `-race`, `check.sh` y guards en verde, cobertura 98,2 %; medido: un evento entregado no asigna nada propio, `BenchmarkPing` de 13 a 14 asignaciones. **DOS preguntas abiertas a Carlos, una a una**: (1) el evento `error` sale solo donde el core ve un error (un 5xx que el handler escribe a mano, el 503 de readiness incluido, no emite; la fila del plan dice «every 5xx»; recomendado: como esta); (2) la operacion `http` arranca antes de conocer la ruta y `Span` no tiene como renombrarla (el exportador aprende el patron por `http.route`; alternativa: anadir `SetName` a `Span`; recomendado: como esta). **N10 (1) DECIDIDA por Carlos el 2026-12-17: como esta** (evento `error` solo donde nucleus ve un error; anotado en plan, papel y PR 53, commit `b7f5544`); **N10 (2) DECIDIDA el 2026-12-17: como esta** (`Span` sin `SetName`). Nada de N10 espera ya a Carlos. **F3-N11 HECHA el 2026-12-17** (PR 54, rama `feat/nucleus-n11`, apilado sobre el 53; pila 49 -> 50 -> 51 -> 52 -> 53 -> 54 sin fusionar y sin CI hasta el 2027-01-01): composicion impresa (`nucleus/composition.go`, `App.Composition`, `WriteText`, golden en `nucleus/testdata/inspect.*`) y comandos (`nucleus/main.go`: `check`, `check --ready`, `config`, `inspect`, todos con `--json`; `<modulo|parte> <comando>`, `Module.Commands`, `Installer.Command`, `Starts`, nombres reservados, `App.ConfigReport`); en local (go 1.26.0) vet, `-race`, `check.sh` y guards en verde, cobertura 98,5 %. **CUATRO preguntas abiertas a Carlos, una a una** (todas amplian o cambian el papel; recomendado: como esta): (1) `WithStdio` (DECIDIDA el 2026-12-17: se queda); (2) `RoleInfo.All` (DECIDIDA el 2026-12-17: se queda); (3) `RouteView.Middleware` como cuenta y `PartView.Uses`/`Exports` (DECIDIDA el 2026-12-18: como esta); (4) el texto de `inspect` cercano al del papel, no igual (DECIDIDA el 2026-12-18: como esta; nada de N11 espera ya a Carlos). **F3-N12 HECHA el 2026-12-18** (PR 55, `feat/nucleus-n12`, apilado sobre el 54): el documento OpenAPI derivado de los endpoints tipados (`nucleus/openapi` con el modelo y `SchemaOf`; `nucleus/openapi_derive.go` con `App.OpenAPI`, `ServeOpenAPI`, `WithOpenAPIInfo`; comando `openapi`; dorado `nucleus/testdata/openapi.json`); en local (go 1.26.0) vet, `-race`, `check.sh` y guards en verde, cobertura 98,4 % y 100 % en `nucleus/openapi`. **TRES preguntas a Carlos, una a una; la (1) DECIDIDA el 2026-12-18: `WithOpenAPIInfo` se queda; la (2) DECIDIDA y CONSTRUIDA el 2026-12-18: el esquema dice que `required` rechaza el cero enviado (`minLength: 1`, `not: {const: 0}`, `const: true`; fila 1 de la tabla del §8.3 enmendada); la (3) DECIDIDA el 2026-12-18: las rutas no tipadas se quedan fuera del documento (fila R11 del papel enmendada). NADA de N12 espera a Carlos; F3-N13 construida después**. **F3-N13 HECHA el 2026-12-19** (PR 56, `feat/nucleus-n13`, apilado sobre el 55): el kit de pruebas `nucleus/nucleustest` (`Start`, cliente JSON con tarro de cookies, `As`, `Stream`, `AssertConforms`, `Observe`, `CheckModule(s)`, `CheckPart`, `HTTPRecorder`), `nucleus/internal/leakcheck` y la opción `First()` de autenticador en nucleus; en local (go 1.26.0) vet, `-race`, `check.sh` y guards en verde, cobertura 98,4 % y 96,0 % en el kit. **TRES preguntas abiertas a Carlos, una a una**: (1) `nucleus.First()` es nueva — DECIDIDA el 2026-12-19: se queda; (2) `Start` sustituye un `WithEnviron` dado a `New` — DECIDIDA el 2026-12-20: como está; (3) `HTTPRecorder.URL` no está en el papel — DECIDIDA el 2026-12-20: el campo se queda. NADA de N13 espera a Carlos. **2026-12-20: A2 decidida (b): una página para los cuatro subpaquetes, `docs/plan/api/nucleus-subpackages.md`, primer commit de la rama `feat/nucleus-n14` (apilada sobre `feat/nucleus-n13`, sin PR todavía); Carlos la acepta subpaquete a subpaquete (`ratelimit` → `pprof` → `webhook` → `circuit`) ANTES del código de N14.** **F3-N14 HECHA el 2026-12-21** (PR 57, `feat/nucleus-n14`, apilado sobre el 56): la página `nucleus-subpackages.md` aceptada por Carlos subpaquete a subpaquete (ratelimit, pprof con dos interruptores, webhook con cabeceras `X-Quantum-Signature`/`X-Quantum-Timestamp`, circuit heredado), `nucleus/ratelimit` y `nucleus/pprof` construidos, y en nucleus `ClientIPFrom` y `WriteProblem`. Comprobado en local (go 1.26.0): vet, tests con -race (raíz 98,4 %, ratelimit 94,0 %, pprof 100 %), `check.sh` y guards. Las rutas propias de nucleus (sondas, documento) no se limitan. **`nucleus.WriteProblem` DECIDIDA por Carlos el 2026-12-21: se queda pública** (segundo nombre nuevo en nucleus que la página aceptada no listaba); nada de F3-N14 queda abierto. Pila 49 → 57 sin fusionar ni CI. **F3-N15 HECHA el 2026-12-22** (PR 58, `feat/nucleus-n15`, apilado sobre el 57): `nucleus/webhook` (un autenticador `Under` el prefijo, HMAC-SHA256 del cuerpo en tiempo constante, tolerancia de timestamp en segundos Unix, tope de cuerpo 413, rol `webhook:<fuente>` que declara la propia parte; `Sign`/`SignAt`) y `nucleus/circuit` (el de gen1 con sus pruebas, sólo cambia el comentario del paquete). Comprobado en local (go 1.26.0): vet, tests con -race (webhook 99,1 %, circuit 97,6 %), fuzz 20 s sin hallazgos, `check.sh` y guards. **DECIDIDA por Carlos el 2026-12-23: una ruta bajo el prefijo cuyo segmento no nombra ninguna fuente se responde siempre 401, diga lo que diga su política; nada de F3-N15 queda abierto.** Sesión cerrada el 2026-12-23. Pila 49 → 58 sin fusionar ni CI. Siguiente F3-N16 (necesita A4 respondida antes), cuando Carlos diga de seguir. **F3-N16 HECHA el 2026-12-27** (PR 59, `feat/nucleus-n16`, apilado sobre el 58): la puerta del core. **A4 DECIDIDA por Carlos el 2026-12-27, las dos mitades**: peso = lista con nombres de los paquetes que enlaza el programa mínimo, ligada a la versión del árbol (no un techo en bytes); sobrecoste = asignaciones por petición como cifra registrada por release de Go, no un límite (la eligió la sesión a petición suya: «toma tú la decisión»), tiempo sólo impreso; la puerta mide la fixture del repositorio, nunca una aplicación. Principio de Carlos: nucleus, quark y orbit en su mínimo no llevan nada que no necesiten; lo nuevo llega por módulos. Construido: `scripts/gate-core.sh` (seis pasos) y job `core` en `ci.yml`; `nucleus/internal/apibench` (32 de los 46 controles de gen1, todos presentes; los otros 14 con destino en su README); `internal/posture` (línea base por entorno y diez filas ASVS); `internal/firewall`; `internal/depcheck` con `testdata/smallest.packages` (6 del core, 1 tercero, 88 estándar; `guard set-version` mueve su línea de versión); `overhead_test.go` con `testdata/allocations.txt`. El banco cazó un defecto: `nucleustest.CheckModule` no fallaba por rutas sin política (corregido). Comprobado en local (go 1.26.0, macOS): la puerta entera con fuzz a 30 s, `check.sh`, guards. NO comprobado: ningún CI (el job `core` no ha corrido nunca), Linux real (por `GOOS=linux go list` la lista coincide), Windows (enlaza un paquete más, `structs`: la prueba fallaría allí; ningún job corre en Windows), go stable. Nada abierto para Carlos. **La capa de nucleus queda completa**: pila 49 → 59 sin fusionar ni CI; el 2027-01-01 relanzar el CI en orden y fusionar sólo en verde y con el sí de Carlos. **F3-C1 HECHA el 2026-12-27** (PR 60, `feat/capabilities-c1`, apilado sobre el 59): el módulo `nucleus/tenancy/v2` entero (C-A6 decidida por Carlos: entero y primero): un middleware tras la autenticación, fuentes en orden (principal, subdominio, cabecera, ruta, propia), id validado y comprobado con `Known`, 400 sin inquilino salvo `NoTenant`, 404 con id mal formado o desconocido, `Lister` para el selector del panel; primer módulo del árbol que requiere nucleus (`go.work` con `use` y `replace` de `nucleus/v2`). Comprobado en local: pruebas con -race (99,2 %), `check.sh`, ensayo de release. Sin comprobar: CI, go stable, Linux/Windows, carril de vulnerabilidades. **Elecciones de la sesión que Carlos debe aceptar o cambiar, UNA A UNA** (notas de F3-C1 en `capabilities.md`): (1) las rutas del core (`/livez`, `/readyz`) sirven sin inquilino — ACEPTADA el 2026-12-27; (2) DECIDIDA el 2026-12-27 contra lo construido: el id se pasa a minúsculas y se recorta antes de validarlo, venga de la fuente que venga y también en `With` (`Acme` es `acme`; `Valid` no normaliza) — ya construido; (3) la primera fuente que responde decide aunque su id sea inválido — ACEPTADA el 2026-12-27; (4) un error de `Known` es 500 — ACEPTADA el 2026-12-27; (5) `With` valida la forma y no pregunta a `Known` — ACEPTADA el 2026-12-27; (6) tres nombres exportados nuevos (`Name`, `AttrTenant`, `DefaultHeader`) — ACEPTADA el 2026-12-28: se quedan públicos. **Las seis elecciones de F3-C1 están respondidas: nada de F3-C1 espera a Carlos.** **F3-C2 HECHA el 2026-12-28** (PR 61, `feat/capabilities-c2`, apilado sobre el 60): el módulo `nucleus/data/v2` (requiere `nucleus`, `nucleus/tenancy` y `quark`, ningún tercero): la parte `db` con su sección, el driver elegido por `db.driver` entre los valores entregados en código, la base de datos abierta al arrancar y cerrada al parar, el check de readiness `db`, `Problem` (clases de error de Quark → problemas), `DB`/`For`/`Tx`, la entrada de pila `data-context` (inquilino, clave de shard, escrituras pegajosas), el error de arranque con tenancy montado sobre una base que no confina, y una operación `sql` por sentencia con su texto y el número de argumentos, nunca sus valores. `Build` recibe un `Opening` (sección, driver, opciones con las que la parte abriría, `CloseOnStop`). nucleus gana `Operation.Start`. Las pruebas que abren base de datos son el módulo NO publicado `nucleus/data/internal/tests` (drivers de SQLite, PostgreSQL y MySQL), y `scripts/lanes/data-engines.sh` las corre sobre los tres motores (paso nuevo del job `engines`). Comprobado en local (go 1.26.0): `-race` en los dos módulos (cobertura conjunta 99,2 %), el carril cuatro veces contra PostgreSQL 16, MySQL 8.0 y MariaDB 11.4 en Docker, `gate-core.sh` (las asignaciones registradas se mantienen), `check.sh`, guards y el ensayo de publicación. Trampa: desde la raíz `go test ./nucleus/data/...` NO entra en un módulo anidado; hay que nombrar también `./nucleus/data/internal/tests/...`. **Hallazgo en Quark, sin arreglar**: una sentencia de una sola fila (`INSERT … RETURNING` en SQLite y PostgreSQL) se informa al enviarla, antes de leer la fila, así que el evento de un insert rechazado no lleva error (diez llamadas a `queryRowStmt`); pide sesión propia de Quark si Carlos quiere. **Elecciones de F3-C2 que esperan a Carlos, una a una** (en las notas de F3-C2 del plan): (1) el módulo de pruebas no publicado y los nombres `QUARK_TEST_*` — ACEPTADA el 2026-12-29; (2) `Operation.Start` y la operación `sql` informada sólo desde el observador de consultas — ACEPTADA el 2026-12-29: el campo se queda; (3) el error de la operación es el nombre de su clase, no el texto del motor — ACEPTADA el 2026-12-29 (límite dicho a Carlos y anotado: sólo cubre el evento `sql`; en un 5xx el evento `error` de nucleus lleva el error del handler con el texto del motor); (4) `ShardKey` recibe `*http.Request` — ACEPTADA el 2026-12-29; (5) tenancy instalado después de `db` es error de arranque — ACEPTADA el 2026-12-31; (6) `Opening` en vez de la sección sola — ACEPTADA el 2026-12-31; (7) nombres exportados que el papel no listaba (`PartName`, `KindSQL`, los siete `Attr`, `Opening`) — ACEPTADA el 2026-12-31: se quedan públicos; (8) cuándo se arregla el hallazgo de Quark — DECIDIDA el 2026-12-31: en una sesión propia de Quark ANTES de F3-C3 (las sentencias de una fila informan su evento tras leer la fila; diez llamadas de `queryRowStmt`; su fila en `sessions/quark.md` la escribe la sesión al abrirse, tras Q18). **Las ocho elecciones de F3-C2 están respondidas: nada de F3-C2 espera a Carlos.** Pila 49 → 61 sin fusionar ni CI. Siguiente, cuando Carlos diga: la sesión de Quark del hallazgo y después F3-C3 (`nucleus/data` II: migraciones y comandos `db`); F4-2 sigue pudiendo ir en paralelo. **F3-Q19 HECHA el 2027-01-02** (PR 62, rama `fix/quark-q19`, apilado sobre el 61, sin fusionar): una sentencia enviada para una fila informa su evento al LEER la fila (`sentRow` en `quark/observe.go`; su `Scan` clasifica el error e informa: 1 fila sin error, 0 filas sin error para `sql.ErrNoRows`, o el error); `queryRowEngine` envía y no informa; por la cadena de middleware `QueryRowFunc` sigue devolviendo `*sql.Row` (ningún nombre exportado cambia); el ejecutor entregado a código de fuera (`observedExec.QueryRowContext`) informa al enviar con `(*sql.Row).Err()`. **Corrección a lo dicho con la elección 8 de C2**: MariaDB TAMBIÉN estaba afectada (envía `INSERT … RETURNING`); de los motores corridos, sólo MySQL enviaba `EXEC`. Comprobado en local (macOS, go 1.26.0, Docker): los tests nuevos fallan antes y pasan después en SQLite, PostgreSQL 16, MySQL 8.0 y MariaDB 11.4; `bash quark/gate.sh postgres mysql mariadb` → `gate: ok`; carril `data-engines` en los tres; banco de motores (nueve controles, `PG-01` sigue en 73 asignaciones); `scripts/check.sh` ok. Sin comprobar: SQL Server y Oracle (el test nuevo de `enginesuite` corre ahí por primera vez en el carril semanal), go stable, Linux. **CUATRO elecciones de Q19 por plantear a Carlos, una a una** (notas de F3-Q19 en `docs/plan/sessions/quark.md`): (1) sin fila no es error de la sentencia (`Rows` 0, sin error); (2) `Duration` llega hasta el final de la lectura; (3) `QueryRowFunc` conserva su firma; (4) una fila que nadie lee no informa nada. **El CI volvió el 2027-01-02 y la cima de la pila salió roja por UN test**: `TestSmallestPackages` (N16) falla en Linux (`runtime/cgo`, que `net` pide donde cgo está activo) y en go stable (cuatro paquetes públicos más: `crypto/mldsa`, `encoding/base32`, `encoding/json/jsontext`, `encoding/json/v2`); lo demás del run 52949807679 pasó (ensayo de release, quark solo, vulnerabilidades, docs). **Arreglado en la rama del PR 59** (`feat/nucleus-n16`, commit `f5ad810`, fusionado hacia arriba en c1, c2 y q19 con `[skip ci]`): una línea `std` es un paquete de la biblioteca estándar que el programa, el core o el módulo YAML importan POR NOMBRE (33; antes 88 enlazados); lo que la biblioteca estándar enlaza por debajo se cuenta y se imprime sin comparar. Pasa con el mismo fichero en macOS, Linux con y sin cgo y Windows (por `GOOS`/`CGO_ENABLED`); go stable sin comprobar en local. **Esto estrecha lo que A4 registra para la biblioteca estándar: elección por plantear a Carlos.** Carlos dijo el 2027-01-02 «ya ha pasado el 1 de enero, lo digo por si ya quieres ir fusionando»: nada fusionado todavía. Medido: un run completo de `ci` gasta unos 50 minutos de runner (engines 28); fusionar los catorce PR (49 → 62) en serie con CI por PR y por push a `main` son unos 1 400 minutos de una cuota de 2 000; la alternativa (un verde en la cima, PR 62, y un verde de `main` al final, con `[skip ci]` en los `merge -s ours` y dejando que el grupo de concurrencia cancele los runs intermedios de `main`) son unos 200. Pregunta hecha a Carlos: cómo fusionar la pila (respondida más abajo). **CI del PR 62 (run 53286586862, la cima de la pila, con el arreglo de la lista): `check (go 1.26.0)`, `check (go stable)`, `core` (la puerta del core entera en Linux por primera vez: `gate-core: ok`), ensayo de release, quark solo, vulnerabilidades, docs y título EN VERDE; `engines` seguía corriendo al cierre (mirarlo al abrir).** El `engines` del run viejo del PR 61 (sin Q19) terminó en verde. Las notas de F3-Q19 y de N16 en el plan aún dicen «Linux y go stable sin comprobar»: corregirlas en el siguiente push de esas ramas (no empujar sólo por eso: cada push a la cima son 50 minutos). Después, cuando Carlos diga: F3-C3. **DECIDIDO por Carlos el 2027-01-02: «verde arriba»** (la pila se fusiona con el verde de la cima y un verde de `main` al final de cada tanda; no un CI por PR). El run 53286586862 terminó verde en sus nueve jobs. **PR 49 → 58 FUSIONADOS el 2027-01-02** (`main` en `e4dd0b0`, árbol igual al de `feat/nucleus-n15`; ramas sin borrar); el run de `main` 53294191379 corría al cierre: mirarlo al abrir. Cómo se hizo: reapuntar la base a `main`, comprobar que el árbol de `main` es el de la rama anterior, crear el commit de unión sin checkout (`git commit-tree <rama>^{tree} -p <rama> -p origin/main -m "Merge main into <rama> [skip ci]"`), empujarlo y `gh pr merge <n> --squash` solo. Trampas: (1) el cuerpo del squash NO lleva los mensajes de los commits de merge, así que `[skip ci]` ahí sólo evita el run del PR y cada squash dispara un run en `main`: cancelarlo enseguida con `gh run cancel`, salvo el último de la tanda; (2) el cuerpo del squash SÍ lleva los mensajes de los commits normales, y `f5ad810` (rama n16) lleva `[skip ci]` en su texto: los squash de los PR 59…62 lo arrastrarán y `main` NO correrá CI tras ellos; para el verde final de `main` hará falta otro push a `main` (un PR pequeño después, por ejemplo el de las notas del plan) o fusionar el último con `--body`; (3) el cuerpo de cada squash lista también los commits de los PR anteriores de la pila (cosmético). Gasto de los nueve runs intermedios cancelados: la API de facturación daba 0 ms al medirlo; en siete arrancaron los ocho jobs (peor caso, 56 minutos). **Quedan 59 → 62 sin fusionar, a la espera de cinco elecciones de Carlos, una a una**: la lista de paquetes de N16 (PR 59; planteada el 2027-01-02, sin respuesta al cierre) y las cuatro de Q19 (PR 62). **Elección 1 de 5 ACEPTADA por Carlos el 2027-01-02: «por nombre»** (la lista de N16 nombra los 33 paquetes estándar que nucleus pide por nombre; anotado en las notas de N16, commit `f113584` en `feat/nucleus-n16`, propagado a c1, c2 y q19 con `[skip ci]`; las notas de F3-Q19 dicen ya lo que dijo el runner, `a1c778d`). Con eso los PR 59, 60 y 61 no tienen elecciones abiertas; el 62 espera a las cuatro de Q19. **El run de `main` con los PR 49 → 58 (53294191379, `e4dd0b0`) terminó VERDE en sus ocho jobs** (engines 33 min). **PR 59, 60 y 61 FUSIONADOS el 2027-01-02** (`main` en `10cf4b5`, árbol igual al de `feat/capabilities-c2`: nucleus completo, `nucleus/tenancy` y `nucleus/data` I en `main`; ramas sin borrar). Como estaba previsto, sus squash llevan `[skip ci]` en el cuerpo y `main` NO corrió CI sobre `08ca5fd`, `5b6d4ff` ni `10cf4b5`: lo que los cubre es el verde de la cima (run 53286586862, árbol de Q19). **Queda abierto sólo el PR 62** (F3-Q19; base ya en `main`, rama `fix/quark-q19` en `8f0c758`, 12 ficheros), a la espera de sus cuatro elecciones, una a una; la primera (sin fila no es error de la sentencia) **ACEPTADA el 2027-01-02** (anotada en las notas de F3-Q19, `cf126c6`); la segunda (`Duration` llega hasta el final de la lectura) **ACEPTADA el 2027-01-02** (`git log` de `fix/quark-q19`); la tercera (`QueryRowFunc` conserva su firma) **ACEPTADA el 2027-01-02**; la cuarta (una fila que nadie lee no informa nada) **DECIDIDA el 2027-01-02: una prueba lo vigila** (`TestEverySentRowIsRead`, `quark/sent_row_guard_test.go`, commit `a4f3bf8`: lee el paquete con tipos y falla si una fila enviada se descarta, se asigna a `_`, se guarda en un struct o se abre por su `*sql.Row`, o si una variable de ese tipo no se lee, informa, devuelve ni pasa; 24 sitios hoy, ninguno sin leer; con un olvido plantado falló nombrándolo; no ve caminos alternativos dentro de una función ni la fila pasada como interfaz `quarkdriver.Row`). **Las cinco elecciones están respondidas: nada de F3-Q19 ni de la pila espera a Carlos.** El CI del PR 62 con la prueba (run 53316698731) terminó VERDE en sus nueve jobs. **PR 62 FUSIONADO el 2027-01-02: LA PILA 49 → 62 ESTÁ ENTERA EN `main`** (`431a6c6`: Quark con F3-Q19, nucleus completo F3-N1…N16, `nucleus/tenancy` (C1) y `nucleus/data` I (C2)). Sobre `431a6c6` `main` no corrió CI propio (el squash lleva `[skip ci]`), pero el run 53316698731 probó ese mismo árbol: corrió sobre el PR ya reapuntado a `main` y el árbol de `main` es el de la rama. NO hace falta el PR pequeño que se decía más arriba: el primer PR que entre (F3-C3) deja un run en `main`. Las ramas de la pila siguen en origin, como las de Quark; el checkout local está en `main` al día. Abiertos sin tocar: los PR 24 y 43 de Dependabot. **Nada espera a Carlos. Siguiente, cuando Carlos diga: F3-C3** (`nucleus/data` II: migraciones y comandos `db`); F4-2 (documentación de Quark) puede ir en paralelo, y F4-4/F4-5 (nucleus) ya tienen su precondición en `main`. Al fusionar el 62 su squash también llevará `[skip ci]`: para el verde final de `main` abrir después un PR pequeño (por ejemplo, el que ponga en el plan que la pila está fusionada) y dejar correr su run de `main`. Pila 49 → 56 sin fusionar ni CI. Siguiente F3-N14 (`ratelimit` y `pprof`; necesita A2 respondida), cuando Carlos diga de seguir: (1) `WithOpenAPIInfo(title, version)` es nueva (sin ella el documento dice `API` y `0.0.0`); (2) `required` sobre un valor enviado como cero: la tabla del 8.3 esta construida tal cual y el esquema no dice que `""`, `0` y `false` se rechazan; (3) las rutas que no son endpoints tipados (`Handle`, `HandleFunc`, `Mount`, sondas) no salen en el documento. Siguiente: F3-N13, apilada sobre el PR 55, cuando Carlos diga de seguir. Carlos pregunto el 2026-12-17 si convenia ir fusionando: se le dieron tres opciones (CI en local con Go estable descargado y fusionar; seguir esperando; fusionar ya) y respondio seguir con N11, sin elegir. Siguiente: F3-N12 (`openapi`), apilada sobre el 54. Siguiente: F3-N11 (comandos, `inspect`, `check --ready`), apilada sobre el 53. **F3-C3 HECHA el 2027-01-02** (PR 63, rama `feat/capabilities-c3`, commit `c45f028`, contra `main`, SIN FUSIONAR; su CI corre): `nucleus/data` gana `Migrations`, `MigrationsPerDialect`, `GoMigrations`, `Seed`, `AllowPending`, `Namespace`, `Registry.Add` y `Opening.MigrateOn`; lo que un módulo pasa en `Use` es su espacio en el migrador de Quark (nombre del módulo, `-` escrito `_`); una capacidad añade el suyo al `Registry`; primero los de capacidades, luego los de módulos por dependencia; al arrancar en desarrollo se aplican las pendientes y fuera el arranque falla salvo `AllowPending`; grupo `db` con nueve comandos (`status`, `migrate`, `rollback`, `diff`, `plan`, `verify`, `seed`, `inspect`, `tenant rls install|verify`). Comprobado en local: las dos baterías con `-race`, el carril `data-engines.sh` contra PostgreSQL 16, MySQL 8.0 y MariaDB 11.4 en Docker (contenedores `c3-*`, puertos 15432/13306/13307), `scripts/check.sh` y los guards. **Cuatro elecciones para Carlos, UNA A UNA, antes de fusionar**: (1) ningún comando `db` arranca la aplicación (el papel decía `Starts: true`; con eso `db migrate` no podría correr en producción con pendientes); (2) `Opening.MigrateOn`, nombre que el papel no tiene; (3) un juego que falta para el motor para el ARRANQUE y no el boot; (4) qué hacer con los cuatro hallazgos de Quark: leer el libro de migraciones envía `CREATE TABLE IF NOT EXISTS` y en PostgreSQL un rol sin permiso de crear tablas NO ARRANCA fuera de desarrollo aunque no haya pendientes (reproducido); no hay función que liste, aprovisione o migre inquilinos (`db tenant list|provision|migrate|migrate-all` sin construir); una migración en Go con SQL a mano exige `AllowRawQueries` en todo el cliente; nada escribe una pareja vacía (`db plan --empty` sin construir). Recomendado: una sesión de Quark (F3-Q20) antes de F3-C4, como se hizo con Q19. Hasta C4 un módulo no puede declarar modelos: su espacio tiene migraciones y ningún modelo. Siguiente tras fusionar y decidir: F3-Q20 o F3-C4.
  **Regla: cada decisión del propietario, una a una y ANTES de pedir
  la fusión.**
- **Vocabulario**: se dice nucleus, no «el núcleo».
- **Trampas**: subagentes en Fable caen por límite;
  con `model: opus`, no. `scripts/estado.sh` anuncia
  «Siguiente: A12»: no conoce QADR-0011.

### Pendientes y régimen de la generación 1 (tal como quedó; inventario, no plan)

- **El próximo tren** (el set del lunes 2026-11-23, o el siguiente que
  tenga algo que publicar): quark, nucleus y orbit no se han movido desde
  1.45.0 salvo lo que las sesiones de la ventana fusionen; los suelos
  módulo→raíz de nucleus (dieciséis a v1.36.0) y de quark (seis a v1.19.1)
  suben como primer commit de cada corte, como siempre; `bump-set`
  regenera ya la guía de migración (D14, quantum#321) sin `--incluye`.
- **Lo del propietario, con los comandos preparados** (D23, D24; tabla
  «Lo del propietario» del plan de A12): (1) Discussions sólo en quantum:
  Settings → General → Features → Discussions — HECHO (activo el
  2026-11-16; QM-42 hecho, quantum#324). (2) Protección de `main` en
  quantum, quark y orbit como la de nucleus, y «Allow auto-merge» en los
  cuatro — DESPUÉS del PR de orbit que lleve el refresco de la matriz de
  módulos a un PR (hoy `release-please.yml` hace `git push` directo a
  `main` tras cada tag y la protección lo rechazaría) y de un job agregador
  «CI Required Gate» en las lanes del paraguas (hoy sus checks son nueve
  nombres distintos). La forma de nucleus, leída el 2026-11-16 con
  `gh api repos/jcsvwinston/nucleus/branches/main/protection`: checks
  requeridos `["CI Required Gate"]` con `strict: true`, `enforce_admins`,
  `required_approving_review_count: 0` con `dismiss_stale_reviews`, sin
  force-push ni borrado, `required_conversation_resolution`. Se replica
  con `gh api -X PUT repos/jcsvwinston/<repo>/branches/main/protection
  --input protection.json` por repo y `gh api -X PATCH
  repos/jcsvwinston/<repo> -f allow_auto_merge=true` en los cuatro. Trampa
  conocida: exigir revisiones aprobadas bloquearía todos los merges (un
  solo humano); «rama al día» se conduce rebasando cada PR apilado antes
  de fusionarlo.
- **GO-2026-6909 (D19)**: el 2026-12-15, `curl -s
  https://vuln.go.dev/ID/GO-2026-6909.json` debe traer `fixed: 0.5.2`; si
  no, chore PR en nucleus moviendo la fecha de
  `scripts/ci/govulncheck_exceptions.txt` al 2027-03-31; si sí, el gate
  marcará la línea como rancia en la siguiente corrida: borrarla.
- **OR-149 (P3, orbit)**: el banco admin flakea en CI (EXT-04 con 405 al
  iniciar sesión, EXT-10 «partial») por el puerto que `tryStart` reserva
  y suelta; tres relanzamientos en el tren de 1.44.0 y uno en el de 1.45.0
  (la lane de integración del paraguas tras fusionar el set). Arreglo
  propuesto en `docs/auditoria/madurez-2026-09-03/orbit.md`.
- **OR-151 (P3, orbit)**: `TestServer_PeerAllowlist_RefusesAPeerItDoesNotDial`
  flakea en CI (visto en la lane de integración del paraguas tras
  quantum#318, con orbit al pin v1.22.0): el servidor rehúsa al peer y el
  cliente recibe `unknown: write envelope: EOF` en vez de PermissionDenied,
  porque la conexión se cierra antes de que el estado llegue; pasa al
  relanzar. Salida propuesta en el mismo informe de orbit: escribir el
  estado antes de cerrar, no una espera en el test.
- **El deploy del sitio unificado**: el run de `deploy.yml` tras
  quantum#319 salió verde; comprobar que la portada sirve 1.45.0; si el
  sitio sigue creciendo, el siguiente tope es la memoria del runner (16
  GB), no el heap.
- **Las 34 filas del §3.0 están `publicado`** desde Quantum 1.43.0
  (2026-11-07): la ventana más tardía abre el 2027-02-07 y el 2.0 no sale
  antes. Lo que queda con fecha: la excepción de `nucleus/scripts/ci/govulncheck_exceptions.txt` (GO-2026-6909 sobre `crewjam/saml` v0.5.2) **caduca el 2026-12-31**; decidido el 2026-11-16 (D19): comprobar el 2026-12-15 (bullet de arriba).
- **Lo que el tren de 1.42.0 dejó al driver** (nace el 2026-10-18; sección
  1.42.0 de `scripts/train/README.md`): `fase_repo` sube los suelos sin
  mirar si hay commits releasables desde el tag (con quark en `docs:` habría
  cortado módulos por delante de la raíz: se saltó la fase a mano);
  `align_set.sh` y manifest-guard §5 no conocen `datasource` ni `ui` (lista
  fija de seis); `align-orbit-pins.sh --check` no mira los pines internos,
  así que el segundo corte de orbit es a mano entero; y la plantilla de
  `orbit-align-notes.sh` es de antes de ADR-012. Ninguno frena un set;
  cada uno cuesta una vuelta a mano. **1.43.0 añade**: el segundo corte
  de orbit sigue a mano (tercer tren seguido); `suite-integral --cierre`
  necesita `NODE_OPTIONS=--max-old-space-size=8192` en el Mac para
  construir el sitio; y correr `guard-of-guards` en local ANTES de
  `--desde paraguas` (regla de 1.37.0) ahorra la vuelta de CI que esta vez
  se pagó.

- **El plan a 5 de 5** manda el orden: ~~A1~~ … ~~A8~~ CERRADOS (1.28.0 …
  1.35.0) → **A9 (Fleet unificado y una sola SPA), EN CURSO y TROCEADO** por
  su `S0` de medición (2026-09-20/21, orbit#500): doce sesiones en
  [`docs/planes/A9-fleet-unificado-una-sola-spa.md`](../../docs/planes/A9-fleet-unificado-una-sola-spa.md),
  `S0` hecha, siguiente `S1` → A10 … → A12. El registro de hallazgos y su
  guard (`umbrella-audit-backlog`) siguen siendo el gate de cada arco; A6, A7
  y A8 lo cerraron con el suyo propio (`umbrella-admin-posture`,
  `umbrella-jobs-posture`, `umbrella-quark-posture`) y A9 propone
  `umbrella-fleet-posture` para el suyo (`S11`). Hallazgos abiertos:
  **OR-56** (P2, A9, el stream superseded que no se termina) y **OR-57**
  (P3, A12, el enlace identidad↔certificado nace opt-in).
- **Los hallazgos que abrió A7, todos CERRADOS en 1.34.0** (queda como mapa de
  qué sesión cerró qué; todos en nucleus salvo uno): **NU-78** (P2,
  `EmitAsync` bloquea al emisor con el techo de concurrencia lleno), **NU-79**
  (P2, un pánico en un handler síncrono se lleva a quien emitió; el `recover`
  sólo cubre el asíncrono), **NU-80** (P2, el proveedor por defecto descartaba
  un job cuyo tipo nadie maneja — **arreglado en nucleus#550**, pendiente de
  fusión), **NU-81** (P3, cero métricas de jobs fuera de asynq, y ninguna del
  outbox) y **NU-82** (P3, el `Inspector` por defecto devuelve ceros). Más los
  dos que verificó `S1`: **NU-83** (P2) y **OR-53** (P2), que son las dos
  mitades de lo mismo — **la vista de colas que A6 entregó es inalcanzable**
  porque `orbit.Config` no tiene por dónde recibir un `tasks.Inspector` y
  `nucleus.Runtime` no expone ninguno. Cada uno tiene su sesión asignada en el
  troceado; NU-83 y OR-53 van a `S3`.
- **Lo que A4 dejó a deber, con su porqué escrito**: la segunda mitad de su
  `S4` —uuid nativo, enums con CHECK, arrays de PostgreSQL, rangos, inet,
  JSONB— no está en el gate del arco y encaja en A8, que ya lleva los tipos
  enterprise. Y **QK-24** (un `GROUP BY` sin proyección deja `SELECT *`,
  inválido fuera de SQLite y MySQL permisivo) avisa desde quark v1.14.0 pero
  no es error: convertirlo rompe a quien depende de esos motores, así que se
  movió a **A12**, donde QADR-0010 acumula lo rompiente.
- **Todo A6 está FUSIONADO y publicado**: del banco (orbit#467) al gate, con
  las once sesiones y sus dos releases de orbit (**v1.10.0**, que publica el
  arco, y **v1.10.1**, que publica OR-51 y existe porque un fix de módulo
  hermano no puede salir por delante de la raíz). Los PRs, por sesión, están
  en el plan del arco; los del paraguas van de **quantum#189** a
  **quantum#205**.
- **Lo que aprendió el tren de A6** está en el §3 y en
  `scripts/train/README.md`: el perfil `scaffold-mvc` del arnés de nucleus no
  podía pasar en NINGUNA rama de release-please hasta nucleus#546; la rama de
  un release PR no se regenera con un commit que release-please no considera
  publicable (y `gh pr update-branch` es además el disparador de su CI); y un
  fix de módulo hermano necesita un cambio del paquete raíz con `Release-As:`
  para no quedar por delante del set.
- **OR-51 CERRADO** (orbit#490, publicado en `quarkdatasource v1.9.1`):
  implementa `datasource.OperatorFilterSource`, así que el panel montado
  sobre Quark contesta los filtros con operador en vez de rechazarlos. Entró
  **tras** la release v1.10.0 de la raíz, que es la que publica
  `datasource.Filter` — la dependencia topológica que el hallazgo describía.
  Dos refusals que se quedan: un operador no expresable se rechaza por su
  nombre, y un comodín en `contains`/`startswith`/`endswith` se rechaza en
  SQLite y Oracle (QK-25) en vez de ensanchar la búsqueda.
- **OR-52, nacido y CERRADO en `S9`**: el id de un export es su clave de
  almacenamiento, que lleva barra, así que `GET /api/exports/{id}` —un solo
  segmento— nunca casó con los ids que el propio panel emite; caía al
  fallback de la SPA y volvía como `200 text/html`, y por eso **el banco
  daba OPS-15 por bueno desde `S0` leyendo una página web**. Sólo se ve al
  cerrar OR-48. La ruta toma `{id...}`. La lección quedó escrita en
  `orbit/docs/admin-bench.md`: en ese panel un 200 no es evidencia hasta que
  algo del cuerpo lo es.
- **NU-77, nacido el 2026-09-17 (P2, arco A7) — y tumbó `main` de orbit**:
  una aplicación que arranca un **outbox sobre SQLite puede fallar el
  arranque**. `app.New` lanza el dispatcher (primera pasada **inmediata**,
  poll de 1 s) ANTES del `OnStart` de los módulos, que es donde se hace
  `AutoMigrate`; y como el DSN de sqlite se pasa pelado, `busy_timeout` queda
  en **0**, así que la contención no espera: falla con `SQLITE_BUSY`. Lo
  destapó el banco de admin al fusionar `S9` (orbit#484), **no un test de
  nucleus — nada en nucleus cubre outbox + SQLite**. No reproduce en macOS
  (0/12 bajo carga, 0/6 con `GOWORK=off`); sí en el runner Linux. El arnés lo
  esquiva pidiendo `busy_timeout` en su DSN (orbit#485), que es el arnés
  haciendo usable SQLite con dos escritores — **el defecto de producto sigue
  abierto**.
- **NU-76, nacido en `S9` (P3, arco A7)**: `outbox.InspectRuntime` cuenta
  TODOS los topics a la vez y no hay forma pública de contar uno solo (ni de
  leer el último error de entrega), así que la vista de correo del panel
  **declara su alcance** en el payload en vez de fingir uno más estrecho.
  Replicarlo dentro de orbit duplicaría el quoting por dialecto del
  framework. Va a A7 (jobs, eventos y tiempo real), NO al gate de A6.
- **QK-25, nacido en `S5` de A6 (P2, A8 → su `S2`)**: el builder de quark no puede emitir
  `LIKE … ESCAPE`, y SQLite y Oracle no tienen escape por defecto, así que un
  `%` en el valor ensancha. `quarkdatasource` rechaza esa consulta en esos dos
  motores en vez de contestarla mal; **la caja de búsqueda arrastra el mismo
  defecto y no se tocó**, porque cambiarla altera el comportamiento de una
  función publicada. Por la ruta de nucleus el escape sí funciona.
- **Lo que `S2` deja dicho y ninguna sesión debe reabrir sin motivo nuevo**:
  los verbos globales `export_data` / `import_data` (sobre `admin:*`) **no**
  llevan alcance de fila ni de campo — conceder uno a un operador confinado
  es darle el rodeo, y quien lo concede lo decide—; el rastro de auditoría
  guarda los valores con sus propias reglas de redacción, así que un campo
  prohibido por política puede seguir siendo legible para quien tenga
  `audit_view`; y el feed en vivo no filtra por estas políticas. Está en el
  ADR-007 de orbit y en la doc pública, no sólo aquí.
- **La trampa que se coló hasta `main`**: la sonda AUD-05 preguntaba si el id
  del registro aparecía **en cualquier parte** del payload de auditoría. Un id
  es un número corto y casa con un timestamp: pasó en el PR y tumbó el CI de
  `main` al fusionar, con los ids ya distintos. En este banco, `Contains`
  sobre un payload no es una medición — se busca LA entrada (acción, modelo,
  record_id). Está escrito en `orbit/docs/admin-bench.md` con las otras
  cuatro.
- **`NU-50` nombra DOS hallazgos distintos en el registro** (visto el
  2026-09-17): uno P3 sin arco sobre `internal/cli/configcommands.go` y otro
  P2 de A4 sobre `pkg/model/meta.go` frente al esquema de quark. Los dos
  están `hecho`, así que hoy no falsea ningún recuento de abiertos, pero el
  registro es la fuente de verdad del gate de cada arco y un id que nombra
  dos cosas hace ambigua cualquier evidencia que lo cite. `umbrella-audit-backlog`
  no comprueba unicidad de id — añadirla es de una línea. Renumerar uno de
  los dos toca los informes que lo citan, así que la decisión (cuál se
  renumera, o si se deja con una nota) no la toma una sesión de arco sola.
- **`umbrella-built-links` se pondrá ROJO EN EL PRÓXIMO TREN, no antes**
  (medido el 2026-09-17, y conviene no confundirlo con un rojo de hoy). El
  guard resuelve los enlaces a repos propios **contra el checkout de los
  submódulos**, y en CI ese checkout es el PIN DEL SET: en `nucleus
  v1.28.0` el directorio `examples/` **todavía existe**, así que la lane
  pasa. En `v1.29.0` ya no está — se borró el 2026-09-12, después de cortar
  v1.28.0 —, de modo que **en cuanto un set pine v1.29.0 la lane se pone
  roja** por dos enlaces: `examples/mvc_api` desde
  `/nucleus/1.15.0/getting-started/project-structure/` y
  `examples/showcase_demo` desde el `intro` de `/orbit/1.9.0/`. En un
  checkout local con los submódulos por delante del set (como el de esta
  sesión) ya falla, y ese es el aviso.
  **Y los dos viven en doc ARCHIVADA** (`website/versioned_docs/version-…`),
  donde cuando se cortó cada snapshot la ruta existía: arreglarlos sería
  reescribir un archivo que existe precisamente para no reescribirse (regla
  en el `CLAUDE.md` de orbit y en el hueco declarado de 1.6.7), y silenciar
  el guard perdería los enlaces rotos de la doc VIVA, que es lo que sí hay
  que cazar. **La decisión es del guard**: excluir los enlaces que nacen
  bajo `versioned_docs/`, o resolverlos contra el tag del snapshot en vez de
  contra el pin. Cualquiera de las dos es un cambio pequeño, pero elegir
  cuál no lo decide una sesión de arco sola — y hacerlo ANTES del tren
  ahorra un rojo a mitad de corte.
- **Decisiones D9…D11 de `M0-E`** (nacidas el 2026-10-23, **decididas el
  2026-11-13, las tres en A**; bloque en `docs/planes/quantum-2.0.md`
  §3.3): D9 hecha en 1.x por `D9-N` (nucleus#662: `generate module`
  escribe las filas comentadas en un root `WithoutDefaults()` sin
  `WithAuthz()`), D10 por `D10-O` (orbit#596/#597), D11 la ejecuta `M1` (en 1.x nada cambia). Ninguna fila del §3.0 depende de ellas; **`D9-N` y `D10-O` publicadas en Quantum 1.45.0 (2026-11-16)**.
- **Lo que sigue esperando al propietario, y ninguna sesión puede cerrar**:
  cerrar el issue automático quantum#263 (lane de integración; quantum#262 lo cerró la sesión el 2026-11-16 con tres lunes en verde; la corrida programada del 2026-11-09 de integration.yml salió roja y la del 2026-11-23 decide); proteger `main` en quark, orbit y quantum y activar `allow_auto_merge` en los cuatro: **decidido el 2026-11-16 (D23), comandos en el bullet «Lo del propietario» de arriba**;
  hacer pública la imagen del CLI en Packages de nucleus; aprobar la corrida
  de quantum-app#21 (queda en `action_required`); y decidir quark#369, que
  sube el `go` mínimo a todos los consumidores de quark.
- **Deuda con fecha de vencimiento, ya vencida y pagada**: los cinco guards
  que A3 dejó escritos esperando a que el pin los contuviera
  (`quark-action-pins`, `nucleus-action-pins`, `orbit-action-pins`,
  `umbrella-deprecations` y `umbrella-supply-chain`) entraron en el set 1.30.0
  con sus fixtures, y con ellos entró el guard de suelos de Dependabot que
  orbit trae en ese mismo pin: el registro pasó de 41 a 47. Sus playbooks de
  `docs/handoff/` se borraron con ellos: eran instrucciones pendientes, y
  dejarlas leería como si aún lo estuvieran.
- **Pendiente de Carlos**: fusionar quantum-app#14 (bump a 1.28.0; sus gates
  ya pasan con los imports de módulos y los doce paquetes clasificados) y
  cerrar quantum-app#13. El paso 2 de QK-8 (quark#352) y la mitad nucleus de
  OR-43 (nucleus#476) salen con la siguiente release de cada pilar. La
  deuda del tren de 1.28.0 (`align_set.sh` de orbit antes de su fase) quedó
  pagada el mismo día: `alinea_pines_orbit` en `train.sh`.
- **QADR-0009 firmado** (2026-09-08): el idioma va por SUPERFICIE. Producto
  (código, comentarios, docs, commits, títulos y cuerpos de PR) en inglés;
  paraguas (commits, PRs, QADRs, informes, runbooks, notas del manifiesto) en
  español; el sitio publicado sigue en inglés por QADR-0007, que queda
  enmendado en su alcance. Los ADRs de los productos quedan FUERA: cada repo
  mantiene su idioma (nucleus inglés; quark y orbit español).
- **Lo que deja a deber el arreglo del auto-bloqueo**: la prueba en vivo. El
  próximo release PR de raíz sola en cualquiera de los tres repos debe
  etiquetar sin receta; si vuelve a fallar, el diagnóstico está en la
  cabecera de `scripts/train/untag-recipe.sh` y el driver aplica la receta.
- **Backlog DX abierto** (del diagnóstico de los arcos DX y DX-2): `quark
  migrate diff`, clasificación de errores exportada de quark
  (`IsUniqueViolation` — hoy degrada a `lib/pq`), ayuda del CLI de nucleus,
  `doctor` unificado, `profile: dev` visible, snapshots de quark congelados,
  índice de ADRs, y la **capa 3 de automatización de docs**: la que REDACTA la
  narrativa, no solo la que mueve versiones (capas 1 y 2 hechas —
  `scripts/bump-set.sh` con `set-notes.py`, `cut_docs_snapshot.sh` + guard de
  frescura; el esqueleto de notes con `REDACTAR` es estructura, no redacción).
- **Roadmap enterprise de nucleus**: Tracks **F** (cloud — Secrets Manager/KMS/
  Lambda, Pub/Sub, Service Bus) y **G** (tooling — doctor unificado, wizard,
  asistentes de migración) siguen abiertos. El **Track E** (seguridad) se cerró
  con evidencia en Quantum 1.16.0.
- **quark**: cierres **S8/S9** pendientes.

**Deuda DECLARADA por escrito (no es olvido; no reabrir sin motivo nuevo):**

- **quark#265** — binder generado de codegen (F6-3b), aplazado por disposición
  escrita. Reabrir solo por type-safety o corrección, no por estética.
- **Rate limiting apagado por defecto** (nucleus): voltear
  `rate_limit_requests: 0` haría que cada despliegue existente empezara a
  rechazar tráfico al actualizar → pertenece a una **major con ventana de
  deprecación**. Escrito así en el roadmap de nucleus (Track E).
- **Huecos del archivo de documentación**: el de orbit empieza en 1.6.7. No se
  fabrican snapshots retroactivos — uno afirmaría que la doc de hoy fue la de
  entonces, justo lo que el mecanismo existe para impedir.

**Vigilancias abiertas (nada que hacer hoy; qué mirar si rebrota):**

- **Flake NO cerrado**: pánico `-race` en el teardown de `pkg/outbox` de nucleus
  (`database/sql.(*Rows).close→awaitDone`), visto UNA vez en CI y no
  reproducible en local. El `Stop` grácil de v1.11.0 elimina el disparador más
  plausible y arregla un abandono real de entregas a medio pase, pero **no se
  declara arreglado**; hay canario de 50 ciclos Start/Stop en la suite. Si
  rebrota: `GOTRACEBACK=all` en linux/amd64, y para recuperar el trace de un
  intento anterior `gh api repos/<r>/actions/runs/<id>/attempts/1/jobs` — un
  rerun verde ESCONDE el pánico (`gh run view` solo enseña el último intento).
- **Prosa que FUE verdad**: la clase de hallazgo que ningún guard caza (la web
  anunciando como «en despliegue» algo que llevaba meses corriendo). Al tocar
  una feature, mirar la página que la describe.

**Régimen operativo vigente (desde Quantum 1.9.0):**

- Certificar = lane semanal verde + CI por repo verde + juicio humano por
  disparadores. **Ya no hay rondas completas de auditoría**; el trabajo entra
  por arcos. Runbook: [`docs/AUDITORIA_CONTINUA.md`](../../docs/AUDITORIA_CONTINUA.md).
- `suite-integral.yml` corre los **lunes 06:00 UTC** e `integration.yml` a las
  **06:30**; una lane roja abre issue automático —y `umbrella-schedule-notify`
  exige ese aviso en toda lane con `schedule:`—. Hoy hay **41 guards**
  registrados y `guard-of-guards` prueba con fixture que cada uno muerde.
- Escribir el set: `scripts/bump-set.sh` (submódulos al tag, los bloques de
  módulos, pins y tablas del README, y desde 1.27.0 la versión de suite por
  QADR-0002, las notes anteriores al CHANGELOG y el esqueleto de las nuevas
  con `REDACTAR`, que `manifest-guard` §0 rechaza hasta redactarlo); el juicio
  lo pone `manifest-guard.sh` después. La
  corrida `suite-integral.sh --cierre` va **TRAS** el tag de suite (QM7-3), y el
  pre-check exige árbol limpio (`QUANTUM_ALLOW_DIRTY=1` solo para iterar en
  local).
- Al cerrar un arco, el snapshot de docs se corta **el último** de los cambios
  de la ronda. El re-pin del showcase ya no existe: los ejemplos salieron del
  árbol el 2026-09-12 y con ellos el paso del tren que los re-pinaba.

## 6. Cómo cerrar la sesión

Actualiza el §3 de este archivo (estado al cierre) con lo que avanzaste y el
próximo foco, para no romper el contexto a la siguiente sesión — entrada nueva
ARRIBA, no al final. El §3 lleva el bloque «Estado vigente» (actualízalo) y
como mucho DOS sesiones: al añadir la nueva arriba, mueve la más vieja, tal
cual, al final de `docs/handoff/sesiones-…md` (o abre un archivo nuevo por
rango de fechas) — `bash scripts/check_handoff_size.sh` lo exige y la lane
lo corre. Si un pendiente del §5 se cierra o nace uno nuevo, tócalo
allí en el mismo cambio: un §5 rancio contradice al §3 y desorienta más que la
ausencia de nota.

Si cambia una decisión de coordinación, abre un QADR sucesor (no reabras uno
aceptado).
