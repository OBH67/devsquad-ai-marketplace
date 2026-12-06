# Changelog

> From 0.7.0 on, this file is written in English. The entries below it (0.6.1
> and earlier) keep their original Spanish text.

## [0.11.2] — 2026-12-06 — The orchestrator can say «nothing left to do»

### Fixed
- The orchestrator's `tools:` list now includes the Factory's `mcp__factory__task_done`. The Factory starts its session as the orchestrator and
  every agent's tool list is closed, so the tool the Factory allowed never reached the agent: it answered «I could not call `task_done`, that tool is
  not available in this session», and the Factory's safety net took a finished project for a failure and asked the director a technical question
  (found in the Factory's manual test R1).

## [0.11.1] — 2026-11-12 — Rules the Factory now enforces by code

### Changed
- The designer is told that the Factory does not ask the person to approve the design until every mock-up, as it is now, has been drawn
  for it (`ver_maquetas`); it calls the tool again after its last change.
- The coder is told that the Factory also compares the texts of the mock-ups' buttons, headings and labels with its code, not only
  the colours and typefaces.
- (Factory side, same day: the Factory asks the BRD, architecture and design approvals itself when a session ends without the
  orchestrator asking; see the Factory's `docs/aprendizaje/34-…`.)

## [0.11.0] — 2026-11-12 — The designer looks at its own drawing

### Changed
- The designer calls the Factory's `ver_maquetas` tool after drawing: a real browser (Chromium on the VM) draws every mock-up of the
  feature on a 390 px phone and a 1280 px desktop, the pictures are written inside the project and the designer reads them as
  images, with what the browser measured (the page scrolls sideways, text cut at the edge, controls under 44 px, text under 14 px).
  It looks, fixes and draws again (two rounds). Until now it drew blind: the three designers of the 0.10.0 test all said so.
- The Factory refuses the design approval while a mock-up scrolls sideways or cuts text on a phone (needs the browser; without it
  the approval is not blocked).
- In a terminal without the Factory the tool does not exist and the designer re-reads its HTML against the checklist.

## [0.10.0] — 2026-11-12 — A design direction instead of a style catalog

### Removed
- The `ui-ux-pro-max` skill (the designer's and the coder's). For a physiotherapy booking app it recommended a landing
  page with testimonials, sky blue `#0EA5E9`, Poppins and Google web fonts (which a mock-up cannot load): the same face for every
  project of the same kind, the opposite of what the person wants. A designer that read it set its presets aside.
- hallmark as a skill (`SKILL.md`, themes, genres, references): it is written for marketing pages. What stays is its
  mechanical checker, `sloplint`, which the Factory runs on every mock-up (it catches real tells: tracked capitals, emoji, a card
  inside a card, a missing `overflow-x: clip`).

### Changed
- The designer follows a **design direction** (`agents/disenador.md`): read the people, set aside the design it would make anyway,
  three directions and one chosen, a `## Direction` (a concrete world, one signature element, three refusals), a palette and fonts
  that do not come from the product category, a `## Traceability` table (every acceptance criterion → the element that shows
  it) and `## Assumptions to confirm`. The checker's rules are in its instructions so it meets them while drawing.
- The coder is told that the Factory compares the mock-ups' `:root` tokens with the project's styles before the closing question.

### How it was decided
Same BRD, three designers (real model, no Bash, same profile): A with both skills, B with neither, C with the direction above.
All three avoided the generic look because the profile asked for earth tones; the direction made the difference in
distinctiveness (C drew the day as a wooden peg rail; B used the usual four stat tiles and numbered steps), in the checker (A 3,
C 11, B 54 findings, the first two with no real FAIL) and in cost (A read the skills: 288 k tokens and 11 minutes; B 133 k and
5; C 171 k and 8). One sample per arm: it shows direction, not statistics.

## [0.9.2] — 2026-11-12 — The orchestrator does not forget to ask for a phase's approval

### Changed
- The orchestrator has a mandatory **checkpoint after every phase**: when the BSA, the architect or the designer returns with
  its document, its very next action is the question that asks the person to approve it (`brd`, `arquitectura`, `diseno`);
  it does not delegate to the next agent, move on or end its turn before asking.
- Each phase agent ends with a line for the orchestrator: «Next step: ask the person to approve …».
- The startup pointer now says **ASK the person now** for the missing approvals, instead of «wait for» them (which read as if a
  question were already open).
- Behind them, the gates stay: the architect cannot start without the BRD approval and the coder cannot start without the
  BRD, architecture and design approvals; the gate's message tells the orchestrator to ask.

## [0.9.1] — 2026-11-12 — A feature that needs a drawing cannot go on without it

### Changed
- The design approval now depends on the BRD's «Screens» table: `aprobar diseno` is refused, and an existing approval stops
  counting (the coder and `listo` are blocked), while a screen the BRD lists for the feature has no mock-up in
  `.devsquad/tracks/<track>/maquetas/`. A feature whose table says «None: this feature has no screen» needs no drawing. The
  rule lives in DevSquad, so it holds in the terminal and in the Factory alike (the Factory only checked it when asking).

## [0.9.0] — 2026-11-12 — Mock-ups belong to a feature, and the approved ones go into the BRD

### Changed
- Mock-ups move from `.devsquad/maquetas/` to **`.devsquad/tracks/<track>/maquetas/`**: they describe the screens of ONE
  feature, not the whole app. A feature with no screen has none and nothing is blocked. The design approval of a track
  covers `diseno.md` and that track's mock-ups only: another feature's mock-ups never make it stale.
- When the person approves the design, **code** adds a section `## Approved designs` (each screen and its file) to
  `brd.md` so the coder follows them; replaced, not repeated, on a second approval. A BRD approval that was valid is renewed
  with it (the section is the very design just approved); a BRD that was not approved, or was stale, is left alone: code
  never blesses text nobody reviewed.
- The BSA writes the BRD's «Screens» table for this feature only; the designer draws only what the feature adds or changes.

## [0.8.0] — 2026-11-11 — BRD, HTML mock-ups and two design skills

### Added
- **BRD.** The BSA writes a Business Requirements Document, `.devsquad/brd.md` (summary for the person in their language,
  goals, scope, business requirements BR-n, user stories US-n with acceptance criteria and their screen, a screens table,
  rules, open questions). Every later phase works from it.
- **BRD approval** (`brd`). The architect cannot start until the person approves the BRD (gate in the PreToolUse hook),
  and a track needs it to move to `listo`. If the BRD changes after the approval, the approval is stale.
- **HTML mock-ups.** The designer draws one self-contained mock-up per screen of the BRD in
  `.devsquad/maquetas/<screen-id>.html` (no JavaScript, nothing from the internet, mobile first, empty and error states).
  The **design approval covers diseno.md and every mock-up**: one changed character, a new screen or a removed one makes
  it stale and blocks the coder until the person approves again. Without mock-ups the fingerprint is the old one, so an
  approval given before 0.8.0 stays valid.
- The coder builds each screen exactly as its approved mock-up (copying its `:root` tokens) and stops if the mock-up does
  not show something the story needs. The architect's tasks name the story (US-n) and the screen's mock-up.
- The architect's and the designer's documents start with an `## In plain words` section in the person's language.
- Vendored skills `hallmark` and `ui-ux-pro-max` (MIT; see `skills/THIRD-PARTY.md`). The designer gets Grep and Glob.

### Compatibility
- A project started before 0.8.0 keeps its `requerimientos.md`: it stands for the BRD in every phase and needs no BRD
  approval.

## [0.7.1] — 2026-10-26 — State files are no longer private to their writer

### Fixed
- `devsquad-estado` wrote `estado.json`, `track.json`, `plan.md` and `spec.md` through
  `tempfile.mkstemp`, which creates files readable only by their owner (mode 0600). When
  the person, the Factory and the agents are different users of the same folder, what one
  wrote the other could not read (`EACCES` when the coder opened `plan.md`). The files now
  get the normal mode of a text file, 0666 minus the umask of whoever writes them.

## [0.7.0] — 2026-10-21 — English (first version for English-speaking clients)

DevSquad AI now works in English. The agents are told to write every file,
record and memory entry in English, even if the person talks to them in
another language.

### Changed
- The five agents and the twelve skills are rewritten in English (frontmatter
  `description:` included, which is what Claude Code uses to choose them).
  Each agent has a "Language" rule: English for everything it writes.
- The messages of the scripts and hooks that the agent or the person reads are
  in English: the gate denials, the startup pointer, the `devsquad-estado`
  output and errors, the memory index, and the hook result sent to the model
  ("HOOK RESULT").
- The templates `spec.md` and `plan.md` and the example profile are in English
  (`## Goal`, `## Acceptance criteria`, `## Tasks`, "DevSquad AI Profile").
- README, plugin manifest and marketplace descriptions are in English.

### Kept as they are (identifiers, not prose)
- Agent names (`orquestador`, `bsa`, `arquitecto`, `disenador`, `coder`), the
  commands (`/devsquad-ai:aprobar`, `/devsquad-ai:cancelar`, `devsquad-estado`
  and its subcommands), track states (`borrador`, `listo`, `en_progreso`,
  `en_revision`, `correcciones`, `verificado`, `bloqueado`, `cerrado`,
  `cancelado`), approval subjects (`arquitectura`, `diseno`, `comandos`,
  `cierre`), closing policies (`humano`, `automatico`), the file names under
  `.devsquad/` and the JSON keys. Renaming them would break existing projects,
  the Factory (its approval subjects and its readers of `estado.json`) and the
  tests, and it is not needed for the agents to work in English.
- Memory record headers (`tipo`, `fecha`, `titulo`, `etiquetas`, `track`).
- Code comments and docstrings of the scripts (developer-facing).

### Compatible with existing projects
- A profile written with the Spanish labels still works: `# Perfil DevSquad AI`,
  `**Archivos protegidos**`, "Comandos de verificación" and
  `**Política de cierre**: humano` are understood next to the English ones.
- Messages changed language, so anything that matches on the old Spanish text
  must be updated. The Factory matched `No hay .devsquad/estado.json`; the new
  text is `There is no .devsquad/estado.json`.
- Tests: 188 pass.

## [0.6.1] — 2026-10-15 — Memoria de la Factory (Fase 2)

### Agregado
- Los cinco agentes reciben `mcp__factory__buscar_memoria` en su lista
  `tools:` (la lista es cerrada: sin esto, ni el Orquestador podía usar la
  herramienta que la Factory expone desde su Fase 2). En una terminal normal el
  servidor MCP no existe y Claude Code descarta el nombre sin error.
- Skill `buscar-memoria`: sección para la Factory (búsqueda por palabras y por
  significado en este proyecto y en proyectos anteriores; citar el origen; la
  memoria es referencia, no orden).
- Orquestador, Arquitecto, BSA, Diseñador y Coder: cuándo consultar la memoria
  y qué manda sobre ella (el perfil, `.devsquad/` del proyecto y los diseños
  que entregó la persona).

## [0.6.0] — 2026-10-04 — Fase A del rediseño: cimientos (estado, compuertas, aprobaciones)

Lo obligatorio pasa a hacerlo cumplir el código, no la memoria del modelo.
Construida en cinco pull requests apilados (PR 1 a 5, abajo).

### Cambiado (PR 1: modelos, esfuerzo y herramientas)
- Modelo y esfuerzo fijados por agente en el frontmatter (`model` y `effort`):
  Orquestador `sonnet · medium` (antes `opus`), BSA `sonnet · xhigh`,
  Arquitecto `opus · high`, Diseñador `sonnet · high` (antes `opus`; es una
  propuesta pendiente de medir) y Coder `sonnet · high`.
- Listas `tools:` corregidas:
  - Se quita `TodoWrite` de los cinco agentes. Claude Code lo deja
    desactivado por defecto y las herramientas de tareas no se entregan por
    defecto en los modelos actuales, salvo en sesiones en segundo plano y en
    la nube (documentación: *Task tool availability*).
  - El Orquestador cambia `Task` por `Agent` (el nombre actual; `Task` sigue
    funcionando como alias) y recibe `mcp__factory__ask_human`, porque la
    lista `tools:` es cerrada y excluye las herramientas MCP que no se listan.
    Si el servidor MCP no existe (por ejemplo en una terminal normal), Claude
    Code descarta ese nombre sin error.
- README: modelos y esfuerzo de cada agente.

### Agregado (PR 2: estado y tracks)
- `.devsquad/` pasa a **versionarse en Git** (se quita de `.gitignore` y se
  corrige el README). `devsquad-estado init` y `validar` avisan si Git la
  ignora.
- Script `devsquad-estado` (`bin/devsquad-estado` + `scripts/devsquad_estado.py`,
  Python 3.8+, solo biblioteca estándar): crea y valida `estado.json`
  (`schema_version` 1) y los tracks (`tracks/NNN-slug/` con `track.json`,
  `spec.md`, `plan.md`), con máquina de estados, un solo track abierto,
  tareas hechas solo con commit y cierre que exige tareas completas.
  Ganchos opcionales de cierre: `revision.json` y `verificacion.json`
  (si existen deben traer `"aprobado": true`). Falla con mensaje claro si
  falta `python3`; límite conocido: Windows sin Python.
- `devsquad-estado migrar` y cadena de migraciones para futuros cambios de
  esquema (hoy solo existe la versión 1).
- Pruebas de comportamiento con `unittest` (`tests/`) y paso en la CI.

### Agregado (PR 3: compuertas por hooks)
- `hooks/hooks.json` (clave `hooks` en el nivel superior) y `scripts/devsquad_hook.py`:
  `PreToolUse` (Agent, Write, Edit, Bash), `SubagentStop` y `Stop`.
  Solo actúan si `agent_type` es `<plugin>:<agente>` de este plugin.
  - Bloquean con exit 2 y mensaje con el paso siguiente: perfil primero, orden
    de fases, track en trabajo para escribir código, archivos protegidos del
    perfil y secretos.
  - `SubagentStop` del coder ejecuta los comandos de verificación del perfil
    (sección nueva «Comandos de verificación»); si no están declarados avisa y
    no bloquea; tope de 3 bloqueos seguidos (contador en `estado.json`) y
    luego escala a la persona.
  - Revisión del resultado del coder (tiene `Bash`): al terminar se comparan
    los cambios de Git contra la línea base guardada al delegarle
    (`linea_base_git` en `estado.json`) y se bloquea, con el mismo tope de 3,
    si hay un `.env*` real (también ignorado por Git), patrones de secretos o
    archivos protegidos modificados. Son barandales contra errores del modelo,
    no una frontera de seguridad frente a `Bash`.
  - Los hooks avanzan el track con `devsquad-estado`: el BSA lo crea, el
    track pasa a `listo` con los tres entregables y tareas en `plan.md`, el
    coder lo lleva a `en_revision` con las tareas completas. (`Stop` **no**
    cierra tracks: ver PR 5.)
- `devsquad-estado cerrar`: si existe `revision.json` o `verificacion.json`,
  el cierre exige el estado `verificado` (las fases B y C lo endurecen solas).
- La skill `iniciar-proyecto` pregunta y guarda los comandos de verificación.

### Agregado (PR 4: arranque atómico y memoria nivel 1)
- Hook `SessionStart` (`startup|resume|clear|compact`) que inyecta un puntero
  generado por script (`devsquad_puntero.py`, máximo 10.000 caracteres) con el
  track activo, la siguiente tarea, el último commit, bloqueos, memoria y el
  siguiente paso sugerido. No se usa `PreCompact`: no puede inyectar contexto.
- Memoria nivel 1: `devsquad_memoria.py` genera `.devsquad/memoria/indice.md`
  (decisiones, aprendizajes y tracks, con ruta) que el Orquestador lee con
  Read; skill `buscar-memoria`. El índice se regenera al arrancar y cuando
  termina un agente.
- El Arquitecto escribe las tareas del `plan.md` del track activo.

### Cambiado (PR 4)
- Prompts alineados con la realidad: el Orquestador, la skill
  `comunicacion-progreso` y el Coder ya no mencionan `TodoWrite` ni
  `estado.md`; el estado vive en `.devsquad/estado.json` y lo avanzan los
  hooks. El Coder hace un commit por tarea y la marca con
  `devsquad-estado tarea <id> hecha --commit <sha>`.

### Cambiado (PR 3)
- El `plan.md` de un track nuevo ya no trae una tarea de relleno: sin tareas
  reales el track no pasa a `listo`.

### Agregado (PR 5: aprobaciones humanas, política de cierre y cancelar)
- **Aprobaciones humanas registradas por código** (`devsquad-estado aprobar
  arquitectura|diseno|comandos|cierre`):
  - El track **no pasa a `listo`** hasta que la persona apruebe la arquitectura
    y el diseño. Cada aprobación guarda fuente (`terminal`/`factory`/`manual`),
    quién y fecha, más la **huella SHA-256** del documento: si el documento
    cambia, la aprobación queda **obsoleta**. El coder tampoco arranca con una
    aprobación obsoleta.
  - **Terminal**: la persona escribe `/devsquad-ai:aprobar <objeto>`; un hook
    `UserPromptSubmit` ve el texto tecleado. Las skills `aprobar` y `cancelar`
    llevan `disable-model-invocation: true` (el modelo no puede invocarlas).
    **Factory**: la Factory registra la aprobación al recibir la respuesta de
    `ask_human` (`kind: "approval"`, `subject`); el contrato queda documentado,
    su implementación es de la Factory.
  - Los agentes no pueden fabricarlas: compuertas que niegan `Write`/`Edit` sobre
    `estado.json` y `track.json`, niegan por `Bash` `devsquad-estado aprobar|cancelar`,
    y el `SubagentStop` del coder detecta cualquier cambio en aprobaciones,
    política, comandos aprobados o cancelaciones respecto a lo que había al
    delegarle. (Barandales contra errores del modelo, no una frontera de seguridad.)
- **Política de cierre por track** (`politica_cierre` en `track.json`): la
  propone el Arquitecto en `arquitectura.md` (queda dentro de la huella
  aprobada), por defecto `humano`.
  - `humano`: criterios objetivos (tareas con commit; si existen
    `revision.json`/`verificacion.json`, estado `verificado` y aprobados) **más**
    la aprobación de cierre, ligada al **commit exacto** (`HEAD`) y obsoleta si
    hay commits nuevos. Al aprobarla, el código cierra el track.
  - `automatico`: lo cierra el código con los criterios objetivos; **se rechaza
    mientras no exista el agente revisor** (`agents/revisor.md`, fase C).
- **`Stop` solo informa** (que el track espera la aprobación de cierre o que ya
  cumple los criterios, una sola vez); nunca cierra ni bloquea.
  *Corrige el PR 3, donde `Stop` cerraba el track.* La única vía por la que un
  hook cierra es la política `automatico`.
- **`devsquad-estado cancelar --motivo ...`** (o `/devsquad-ai:cancelar`): pide
  motivo, el track pasa a `cancelado`, queda libre el lugar único y se conserva
  el historial (`cancelacion` con motivo, estado previo, quién y cuándo).
- **Huella de los comandos de verificación del perfil**: solo se ejecutan si la
  persona aprobó su huella actual (`devsquad-estado aprobar comandos`); si
  cambian, no se ejecutan, el track no avanza y se pide una nueva aprobación.
- El puntero de arranque muestra las aprobaciones, la política de cierre y el
  siguiente paso (esperar aprobación, esperar cierre...).
- Prompts: el Orquestador sabe pedir cada aprobación según el modo (terminal /
  Factory) y nunca las registra; el Arquitecto declara la política de cierre;
  `iniciar-proyecto` pide aprobar los comandos.
- Escenarios de integración (`tests/test_integracion.py`) y CI con una matriz de
  Python 3.8 a 3.13.

### Límites conocidos de la 0.6.0
- Las compuertas son **barandales contra errores del modelo, no una frontera de
  seguridad frente a `Bash`**; el aislamiento real exige el sistema operativo.
- Requiere `python3` (3.8+); sin él los hooks fallan sin bloquear. Windows sin
  Python/`sh`: no soportado.
- La parte de la Factory del contrato `ask_human` (`kind`, `subject`) no está
  implementada; hasta entonces se puede usar `devsquad-estado aprobar ... --fuente factory`.
- Quedan pendientes para la fase B: ver `docs/devsquad/pendientes-fase-b.md` en
  `ai-software-factory`.

## [0.5.1] — Fix: sesión mostraba proyecto de otra carpeta al pedir "proyecto nuevo"

Bug real reportado en uso: alguien creó una carpeta nueva para un proyecto
distinto, pero la sesión de Claude Code seguía abierta en la carpeta del
proyecto anterior. El Orquestador leyó y mostró el `.devsquad/estado.md`
real de ese proyecto anterior (comportamiento técnicamente correcto: la
sesión sigue apuntando ahí), pero nunca dijo explícitamente que el problema
era la carpeta, y ofreció opciones (archivar, proyecto nuevo, descartar,
continuar) que no resuelven una sesión anclada al lugar equivocado.

### Corregido
- Nueva sección **"Verificación de carpeta de trabajo"** en el Orquestador,
  que corre antes que cualquier otra cosa, incluso antes de leer
  `.devsquad/perfil.md`. Si la persona menciona un proyecto nuevo o una
  carpeta distinta y lo que hay en el `.devsquad/estado.md` de la carpeta
  actual no coincide, el Orquestador ahora lo dice primero, con la ruta
  completa de la carpeta en la que está parado, y explica que una sesión de
  Claude Code no puede cambiar de carpeta por sí sola — hace falta abrir
  una terminal nueva dentro de la carpeta correcta. Las opciones de cómo
  proceder solo se ofrecen después de confirmar si fue un error de carpeta
  o una decisión real.
- `README.md`: nueva sección **"Cómo iniciar un proyecto nuevo, separado
  del anterior"** con los pasos correctos (carpeta nueva → terminal nueva
  dentro de ella → `claude` ahí), y se corrige el conteo de agentes (decía
  4, ya son 5 desde que se agregó el Diseñador en 0.2.0) y la lista, que no
  incluía al Diseñador.

## [0.5.0] — Estándares técnicos reales de arquitectura, backend y frontend

> Nota de mantenimiento: `plugin.json` se había quedado en `0.3.0` aunque
> el CHANGELOG ya documentaba `0.4.0`. Se corrige aquí a `0.5.0` para que
> vuelva a reflejar la última versión publicada.

Profundiza la parte técnica de Arquitecto, Coder y Diseñador con
estándares de la industria, sin convertirlos en checklists que abrumen a
un POC pequeño ni a una persona no técnica — todo pasa por el marco de
costo/impacto ya existente.

### Agregado
- **Skill `estandares-backend`** (Coder): principios SOLID, Clean
  Architecture y separación en capas, diseño de APIs (códigos HTTP,
  OpenAPI/Swagger), autenticación (OAuth2/JWT), validación y control de
  acceso, pruebas automatizadas (unitarias/integración/e2e), CI/CD,
  rendimiento (índices, rate limiting) y observabilidad. Incluye una
  **rúbrica cuantificable de calidad de código** (100 puntos: correctitud,
  seguridad, SOLID, pruebas, legibilidad) con un umbral mínimo de 80/100
  para considerar un incremento "terminado" — responde directamente al
  pedido de poder calificar objetivamente si un código está bien hecho.
- **Skill `estandares-frontend`** (Diseñador y Coder): accesibilidad
  (WCAG: HTML semántico, ARIA, navegación por teclado), diseño responsivo
  con breakpoints, sistemas de diseño con Atomic Design, jerarquía visual
  y feedback de interacción, rendimiento de frontend, y leyes de UX (Ley
  de Hick, Ley de Fitts).
- **Skill `arquitectura-tecnica` ampliada** (Arquitecto): definición de
  atributos no funcionales (ANF), análisis de compromisos estilo ATAM
  aplicado de forma proporcional (nombrar el trade-off, no un proceso
  formal completo), patrones de arquitectura y descomposición modular, y
  estándares de calidad de referencia (ISO/IEC 25010, ISO/IEC 5055, CMMI,
  IEEE 730) — estos últimos marcados explícitamente como opcionales según
  el tamaño del proyecto, nunca obligatorios por defecto.
- El Arquitecto ahora documenta explícitamente en `arquitectura.md` los
  atributos no funcionales objetivo, el patrón de arquitectura elegido, y
  el compromiso de calidad de cada decisión no obvia.
- El Diseñador ahora define también breakpoints responsivos, agrupa
  componentes con Atomic Design, y aplica las leyes de UX al definir
  layout — todo documentado en `diseno.md`.
- El Coder ahora tiene la herramienta **WebSearch**: antes de aplicar un
  patrón o convención, verifica si sigue siendo la práctica recomendada en
  la versión actual del lenguaje/framework/librería en uso, en vez de
  confiar solo en lo que sabe de memoria.

### Cambiado
- El Coder ahora usa `estandares-backend` y/o `estandares-frontend` según
  la capa que esté tocando, además de la skill general
  `implementacion-calidad` (que queda como la capa transversal: secretos,
  incrementos pequeños, manejo de errores).
- `diseno-ui` ahora se referencia junto con `estandares-frontend` en vez
  de duplicar accesibilidad/responsividad/Atomic Design — `diseno-ui` se
  queda enfocada en paleta, tipografía, contraste y estados.

## [0.4.0] — Soporte de stack declarado y archivos protegidos

> Nota de versionado: esta entrada se pidió como `[0.2.0]`, pero ese número
> ya existe más abajo (["Aprendizajes de la primera prueba real
> end-to-end"](#020--aprendizajes-de-la-primera-prueba-real-end-to-end)) y
> la última versión publicada es `0.3.0`. Se numeró como `0.4.0` para no
> duplicar historial. El título es el solicitado.

Cierra tres huecos detectados al exponer DevSquad AI a un caso que el diseño
original no contemplaba: una persona técnica que ya llega con su propio
stack decidido (ej. Python + Ollama local, sin nube) y con código terminado
que no debe regenerarse.

### Agregado
- **Pregunta de stack en la inicialización** (`iniciar-proyecto`): ahora se
  pregunta si el stack ya está decidido o si lo propone el Arquitecto. Si ya
  está decidido, la persona lo describe en sus palabras (lenguaje,
  frameworks, dónde corre, restricciones duras como "sin APIs de pago" o
  "todo local") y se guarda tal cual, sin traducirlo ni completarlo.
- **Pregunta de archivos protegidos en la inicialización**: se pregunta si
  hay código o archivos ya terminados que no deben regenerarse, con ejemplos
  para quien no entienda la pregunta, y se guardan como lista de rutas o
  patrones.
- Ambas preguntas son **independientes del nivel técnico**: alguien técnico
  puede querer igual que le propongan el stack, y alguien no técnico puede
  traer una restricción real de su empresa.
- `.devsquad/perfil.md` ahora incluye dos campos nuevos: **Stack** y
  **Archivos protegidos**.
- El skill de inicialización debe **confirmar en una frase lo que entendió**
  de cada uno de esos dos campos antes de continuar — no interpretar en
  silencio y avanzar.
- Nueva sección **"Archivos protegidos"** en el Coder: antes de escribir o
  modificar cualquier archivo, revisa esa lista del perfil; si hay
  coincidencia, se detiene y pregunta explícitamente en vez de editar o
  regenerar por su cuenta, aunque crea que lo está mejorando.

### Cambiado
- **El Arquitecto ya no tiene un stack por defecto hardcodeado.** Ahora
  sigue una jerarquía de decisión: (1) si `.devsquad/perfil.md` declara un
  stack, ese stack es autoritativo y no se cuestiona ni se ofrecen
  alternativas por cuenta propia; (2) si no hay stack declarado, el
  Arquitecto propone, y Next.js + Supabase + Vercel sigue siendo un default
  razonable pero debe justificarse según los requerimientos, no aplicarse
  automáticamente. La regla de transparencia de costo/impacto no cambia y
  aplica en ambos casos.
- **El "Límite de alcance" del Arquitecto ahora se mide por complejidad
  operativa, no por tipo de proyecto.** Antes excluía todo lo que no fuera
  "funcionalidad básica de tipo ERP/CRM". Ahora el dominio es libre (un
  pipeline local de agentes de IA, una herramienta de datos, un CLI o un ERP
  simple son igual de válidos) y lo que queda fuera es la orquestación
  distribuida a escala productiva (Kubernetes multi-nodo, service mesh,
  colas de mensajería de alto volumen). El archivo incluye un ejemplo de
  cada lado.
- **El Orquestador ahora pasa el contexto de "Stack" y "Archivos
  protegidos"** explícitamente al delegar en arquitecto o coder, en vez de
  asumir que el subagente los va a leer por su cuenta — mismo principio que
  ya aplicaba al resto del perfil, porque cada subagente arranca sin memoria
  de la conversación.
- `README.md`: la descripción del Arquitecto ya no implica un default
  incondicional de Next.js + Supabase + Vercel.

## [0.3.0] — Experiencia de usuario y skills especializadas

### Agregado
- **Progreso siempre visible**: el Orquestador ahora mantiene una lista de
  fases con TodoWrite, anuncia cada delegación antes de hacerla, y da
  señales de vida durante trabajo largo. Antes, la persona quedaba perdida
  después de las preguntas iniciales sin saber qué estaba pasando.
- **Fase de preparación del entorno**: nueva skill `preparar-entorno` que
  verifica que Node/npm/git (o lo que requiera el stack) estén instalados
  antes de escribir código, guía la instalación, y avisa explícitamente
  sobre pedir autorización a TI en computadoras de trabajo restringidas.
- **Skill dedicada por agente**, con estándares y mejores prácticas:
  - `descubrimiento-requerimientos` (BSA): criterios INVEST, priorización,
    banco de preguntas, definición de "terminado".
  - `arquitectura-tecnica` (Arquitecto): protocolo de selección de stack,
    seguridad por defecto (RLS, mínimo privilegio), documentación de
    variables de entorno.
  - `diseno-ui` (Diseñador): paleta con propósito, contraste mínimo 4.5:1,
    tipografía, estados vacío/error.
  - `implementacion-calidad` (Coder): incrementos pequeños, manejo de
    errores, validación en cliente y servidor, seguridad de secretos.
  - `comunicacion-progreso` (Orquestador): estándares de qué comunicar
    antes, durante y después de cada fase.

### Cambiado
- **El stack ya no se asume.** El Arquitecto ahora pregunta: a personas no
  técnicas les ofrece el kit básico de despliegue como recomendación
  explícita ("¿quieres que lo use?"), y a personas técnicas les pregunta
  directamente qué stack buscan. Antes daba por hecho Next.js + Supabase +
  Vercel sin consultar.
- El Arquitecto ahora documenta en su entregable qué herramientas locales y
  qué variables de entorno necesitará el proyecto, para poder avisar con
  anticipación.

## [0.2.0] — Aprendizajes de la primera prueba real end-to-end

Basado en la retrospectiva de la app "Mis Gastos" (primer proyecto de
prueba completo, de idea a app funcionando localmente).

### Agregado
- Nuevo agente **Diseñador UX/UI** (`disenador`, Opus), colocado entre
  Arquitecto y Coder. Define paleta, tipografía, layout y estados de cada
  pantalla antes de que se escriba código — el diseño anterior era pobre
  porque nadie era dueño de estas decisiones.
- El Coder ahora lee y sigue `.devsquad/diseno.md` como parte obligatoria
  de su contexto, y tiene instrucción explícita de eliminar estilos
  heredados de la plantilla base que contradigan el diseño definido.

### Corregido (bugs de comportamiento encontrados en la prueba real)
- El Orquestador ya no debe adjuntar archivos `.env*` ni ningún archivo
  con contraseñas/keys/tokens como adjunto — antes lo hizo sin que se lo
  pidieran, exponiendo una service role key.
- El Orquestador ahora advierte de forma proactiva, antes de pedirle a la
  persona que copie salida de terminal, que no la pegue en el chat si
  incluye secretos — antes solo corregía después de que ocurría.
- El Orquestador ahora debe hacer una verificación visual (si tiene
  herramienta de navegador disponible) antes de decir "ya puedes probarlo"
  por primera vez — un bug de contraste llegó a producción de prueba
  porque nadie lo revisó visualmente antes de la entrega.

## [0.1.0] — Fase 1 (prototipo interno)

### Agregado
- Agente Orquestador (Opus) como punto de entrada y director de proyecto.
- Agente BSA (Sonnet) para descubrimiento de requerimientos.
- Agente Arquitecto (Opus) con regla de transparencia de costo/impacto.
- Agente Coder (Sonnet) para implementación siguiendo el diseño acordado.
- Skill de inicialización de perfil (`iniciar-proyecto`).
- Marketplace local instalable vía `/plugin marketplace add`.

### Pendiente (fases siguientes)
- Agentes Reviewer, Cybersecurity, QA y Deployment.
- Guía de extracción segura de API keys/tokens.
