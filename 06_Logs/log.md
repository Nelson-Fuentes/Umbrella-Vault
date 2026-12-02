# Log de la Base de Conocimiento — Umbrella

Bitácora append-only de operaciones (`ingest`, `query`, `lint`) sobre esta bóveda.

## [2026-12-01] ingest | Bootstrap inicial de la bóveda (Modelo Híbrido)
- Creada la estructura completa de carpetas (`00_Schema` a `06_Logs`) y el schema `LLM_WIKI_SCHEMA.md`.
- Creadas las 7 plantillas de nota (`modulo`, `regla`, `entidad`, `flujo`, `arquitectura`, `sintesis`, `indice`).
- Creados los índices de nivel superior (`index`, `IDX-Architecture`, `IDX-Modules`, `IDX-Business_Rules`, `IDX-Queries`) y el MOC, todos vacíos: el proyecto aún no tiene código fuente ni stack definido.
- No se ejecutó Graphify (Paso 1) ni el primer Ingest de código (Paso 4): no hay submódulo de código todavía. Pendiente para cuando exista.
- No se usó el plugin/metodología SDD Umbrella para este bootstrap, por decisión explícita del usuario.

## [2026-12-01] ingest | Primer módulo: adaptación a gestión de proyectos
- Creado el módulo `gestion_proyectos`: [[MOD-gestion_proyectos]] (hub) y su índice [[IDX-Business_Rules-gestion_proyectos]].
- Creadas las reglas [[RN-gestion_proyectos-001-agnosticismo-de-proveedor]], [[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]] y [[RN-gestion_proyectos-003-alcance-solo-cliente]], y la entidad [[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]].
- Creada la nota de arquitectura [[ARQ-001-capa-de-integracion-agnostica]] (capa de adapter sobre el proveedor de gestión de proyectos).
- Actualizados los índices `IDX-Modules`, `IDX-Business_Rules`, `IDX-Architecture` y el `MOC_Mapa_de_Contenido`.
- Origen: decisión de producto comunicada por el usuario (no hay código todavía); todas las notas quedan `confianza: confirmado` y `revisado: false`, pendientes de validación humana formal.

## [2026-12-01] ingest | Formalización de las reglas del manual de marca
- Creado el módulo `identidad_visual`: [[MOD-identidad_visual]] (hub) y su índice [[IDX-Business_Rules-identidad_visual]].
- Creada la entidad [[ENT-identidad_visual-001-isotipo]] y las reglas [[RN-identidad_visual-001-area-de-resguardo-y-tamano-minimo]], [[RN-identidad_visual-002-uso-incorrecto-del-isotipo]], [[RN-identidad_visual-003-paleta-y-contraste]], [[RN-identidad_visual-004-tipografia-y-licencia]] y [[RN-identidad_visual-005-iconografia-recomendada]].
- Actualizados `IDX-Modules`, `IDX-Business_Rules` y el `MOC_Mapa_de_Contenido`.
- Origen: `brand/BRAND.md` (fuera del Vault; los binarios SVG y tokens CSS/JSON siguen viviendo solo en `brand/`, nunca duplicados aquí). Decisión explícita del usuario de formalizar estas reglas en el Vault en vez de dejar solo un puntero. Notas `confianza: confirmado`, `revisado: false`.

## [2026-12-02] ingest | Spec 002: gestión de GitHub Projects en el workspace
- Creadas las entidades [[ENT-gestion_proyectos-002-proyecto-github]] y [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]], el flujo [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]] y las reglas [[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]] a [[RN-gestion_proyectos-011-configuracion-umbrella-simulada]].
- Actualizados el hub [[MOD-gestion_proyectos]] (responsabilidad, código de Core y Desktop, discrepancias abiertas), [[IDX-Business_Rules-gestion_proyectos]], [[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]], [[ARQ-001-capa-de-integracion-agnostica]] (flujo técnico ya no pendiente) y [[RN-gestion_proyectos-003-alcance-solo-cliente]] (corregido: sí persiste un registro SQLite local).
- Notas con `revisado: false`: editadas directamente. Ninguna nota `revisado: true` del módulo se tocó.
- Hallazgos (pendientes, registrados en MOD-gestion_proyectos): FR-018 (renombrado se muestra disponible), FR-019 (barra lateral descarga todas las páginas), configuración simulada (no escribe en GitHub), uso de `viewerCanUpdate` como permiso de administración sin validar, T053 sin completar, HomeScreen inalcanzable (la ruta `/` redirige siempre a `/projects`) con 2 pruebas golden fallando, y submódulos de código sin nota propia.
- Sin cambios en `IDX-Modules`, `IDX-Architecture` ni `MOC_Mapa_de_Contenido`: no hubo módulo nuevo, ni nueva carpeta, ni cambio de dependencias entre módulos.

## [2026-12-02] update | Retirada de HomeScreen en Umbrella-Desktop
- Se retiró la pantalla `HomeScreen` de `Umbrella-Desktop`. La ruta `/` redirige a `/projects`, que pasa a ser la única pantalla del workspace.
- Se añadieron goldens nuevas de `/projects` (`projects_screen_empty.png`, `projects_screen_projects.png`) y se eliminaron las de `HomeScreen`.
- Actualizado [[MOD-gestion_proyectos]]: el hallazgo de `HomeScreen` sale de las discrepancias abiertas y la retirada queda reflejada en la sección de submódulos.
- Notas con `revisado: false`: editadas directamente.
