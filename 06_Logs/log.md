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

## [2026-12-03] ingest | Spec 003 en Umbrella-Core
- Incorporado [[MOD-project_config]] con su índice [[IDX-Business_Rules-project_config]], dos entidades, cuatro reglas y el flujo de vinculación.
- Actualizados los índices de módulos y reglas de negocio y el mapa de contenido con el uso de la sesión pública de autenticación.
- Origen: implementación en `Umbrella-Core/src/modules/project_config/` y artefactos de la especificación 003.

## [2026-12-04] ingest | Navegación a la configuración en Umbrella Desktop
- Actualizados [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]] y [[FLU-project_config-001-vinculacion-de-repositorios]] con los accesos a configuración y la apertura automática tras agregar o crear.

## [2026-12-04] ingest | Permisos de repositorio y selección de carpeta
- Actualizados [[MOD-project_config]] y [[FLU-project_config-001-vinculacion-de-repositorios]] con el permiso OAuth `repo` y el selector de carpetas local.

## [2026-12-04] ingest | Guardado explícito y submódulo como Vault
- Actualizadas [[RN-project_config-002-submodulos-directos]], [[RN-project_config-004-guardado-concurrente]] y [[FLU-project_config-001-vinculacion-de-repositorios]] con el borrador, el guardado global y la selección de Vault desde Submódulos.

## [2026-12-04] ingest | Tableros por proyecto Umbrella activo
- Actualizadas las entidades [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]] y [[ENT-project_config-001-proyecto-conocido]] y la regla [[RN-gestion_proyectos-005-registro-interno-define-agregado]].
- El router sincroniza el identificador activo con Workspace. SQLite migra los registros previos al identificador vacío.

## [2026-12-04] ingest | Confirmación del asistente y selección de repositorios
- Actualizado [[FLU-project_config-001-vinculacion-de-repositorios]] con el guardado al confirmar el paso 3 y la consulta de propietarios de destino.
- Actualizado [[ENT-project_config-001-proyecto-conocido]] con la distinción entre «sin configurar» y una lectura fallida.

## [2026-12-05] ingest | Tablero activo y correcciones de la revisión
- Creadas [[RN-gestion_proyectos-012-tablero-activo]] y [[RN-project_config-005-borrador-de-configuracion]] (separada de [[RN-project_config-004-guardado-concurrente]]).
- Corregido [[FLU-project_config-001-vinculacion-de-repositorios]] (el sidebar ya no abre la configuración) y agrupado por tipo [[IDX-Business_Rules-project_config]].
- Actualizados enlaces e índices relacionados.
- Hallazgo pendiente: [[MOD-project_config]] usa la sesión de autenticación, pero no existe nota de ese módulo que enlazar en `depende_de`.

## [2026-12-05] ingest | Alta con destino y asociación local

- Actualizados [[FLU-project_config-001-vinculacion-de-repositorios]] y [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]] con el asistente de alta y clonado cancelable.
- Actualizados [[ENT-project_config-001-proyecto-conocido]], [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]] y [[RN-gestion_proyectos-005-registro-interno-define-agregado]] con la asociación SQLite y la transición de registros históricos.
- Fuentes: implementación en `Umbrella-Core` y `Umbrella-Desktop`, FR-033 a FR-037 de 003 y FR-005, FR-010 y FR-014 de 002.

## [2026-12-05] ingest | Quitar de Umbrella

- Actualizadas [[ENT-project_config-001-proyecto-conocido]], [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]], [[RN-gestion_proyectos-006-quitar-solo-registro-local]] y [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]] con la baja local, la selección y la vuelta a pendientes.
- Fuente: FR-038 de 003 y la implementación de `remove_known_project`.

## [2026-12-05] ingest | Clonado y sincronización del alta

- Actualizado [[FLU-project_config-001-vinculacion-de-repositorios]] con la decisión ante fallos de submódulos, la reutilización de la copia local y el aviso de sincronización.
- Fuentes: FR-036 y FR-037 de 003, `clone_git_datasource.rs` y `setup_project.rs`.

## [2026-12-05] ingest | Chat con agentes y terminal por proyecto

- Creados [[MOD-agent_chat]] y su índice con notas sobre continuidad, resolución de skills y adjuntos locales.
- Creados [[MOD-terminal]] y [[RN-terminal-001-pegado]] con las condiciones de transferencia de comandos y la salida adjunta al borrador.
- Actualizada [[FLU-project_config-001-vinculacion-de-repositorios]] con la entrada a Vista general y el acceso directo de configuración.
- Actualizados los índices de módulos y reglas y el mapa de contenido.
- Pendientes las comprobaciones reales de T001 y T003 y la aceptación integral de T050. Las pruebas automatizadas del chat usan simulaciones o flujos grabados.

## [2026-12-05] lint | Notas del chat y la terminal

- Comprobados los ocho archivos nuevos. Sus enlaces internos resuelven, las rutas de código citadas existen y cada archivo figura en la cascada de índices.

## [2026-12-05] ingest | Ejecución en terminal y compactación con adjuntos

- Actualizadas [[RN-terminal-001-pegado]] (pegar y ejecutar) y [[FLU-agent_chat-001-continuidad]] (adjuntos al compactar y entrega del historial).

## [2026-12-06] ingest | Conservación de sesiones nuevas de chat

- Actualizada [[FLU-agent_chat-001-continuidad]] con la hora de gracia para las sesiones vacías y su visibilidad en el historial. Fuente `sessions.rs`.

## [2026-12-06] ingest | Vinculación de un Vault existente

- Creados [[MOD-knowledge_vault]], su índice y [[FLU-knowledge_vault-001-vincular-submodulo]].
- Actualizados el mapa de contenido y [[ENT-project_config-002-configuracion-del-proyecto]] con el bloque opcional `vault`.

## [2026-12-06] ingest | Vault en el repositorio de especificaciones

- Creado [[FLU-knowledge_vault-002-vincular-mismo-repositorio]] con la selección de carpeta y el filtro para la alimentación.
- Actualizados [[MOD-knowledge_vault]] y [[IDX-Business_Rules-knowledge_vault]] con la segunda modalidad de vinculación.

## [2026-12-06] ingest | Reconocimiento de un Vault existente

- Creado [[FLU-knowledge_vault-003-reconocer-estructura]] y enlazado desde el módulo, su índice y el flujo de vinculación como submódulo.

## [2026-12-07] ingest | Aprobación de reglas de estructura del Vault

- Creado [[FLU-knowledge_vault-004-aprobar-reglas]] y enlazado desde el módulo, el índice y el reconocimiento de estructura.

## [2026-12-07] ingest | Mezcla de reglas de los agentes

- Creado [[FLU-knowledge_vault-005-mezclar-reglas-de-agentes]] y enlazado desde el módulo y su índice.

## [2026-12-07] ingest | Alimentación y aprobación masiva del Vault

- Añadidos [[FLU-knowledge_vault-006-alimentar]], [[FLU-knowledge_vault-007-aprobar-notas]] y [[FLU-knowledge_vault-008-guardar-en-git]] al módulo y su índice.

## [2026-12-07] ingest | Inicialización de un Vault nuevo

- Añadido [[FLU-knowledge_vault-009-inicializar-vault]] y enlazado desde el módulo, su índice y el flujo de vinculación en el mismo repositorio.

## [2026-12-07] ingest | Cambios de sesión y vista previa

- Añadidos [[ENT-agent_chat-001-linea-base-de-sesion]] y [[FLU-agent_chat-002-cambios-de-sesion]] al índice del chat.
- Enlazado el flujo de cambios con [[FLU-knowledge_vault-007-aprobar-notas]] y actualizado el mapa de contenido.

## [2026-12-07] ingest | Quitar o cambiar el Vault

- Añadido [[FLU-knowledge_vault-010-quitar-vault]] y enlazado desde el módulo, su índice y los flujos de vinculación.

## [2026-12-08] ingest | Estado y vista previa de notas del Vault

- Actualizados [[FLU-knowledge_vault-006-alimentar]] y [[FLU-knowledge_vault-007-aprobar-notas]] con las claves de estado admitidas y la vista previa.

## [2026-12-08] ingest | Configuración de estados por Vault

- Actualizados [[FLU-knowledge_vault-004-aprobar-reglas]], [[FLU-knowledge_vault-006-alimentar]] y [[FLU-knowledge_vault-007-aprobar-notas]] con la declaración, precedencia y uso del campo y valores del Vault.

## [2026-12-08] ingest | Correcciones de revisión de la especificación 005

- Actualizados [[FLU-knowledge_vault-003-reconocer-estructura]] y [[FLU-knowledge_vault-008-guardar-en-git]] con la selección de reglas y las condiciones de guardado en Git.
- Actualizado [[FLU-agent_chat-002]] con la frecuencia de refresco y la numeración de las líneas en comparaciones por tramos.

## [2026-12-09] ingest | Inicialización del Vault y títulos del registro local

- Actualizado [[FLU-knowledge_vault-009-inicializar-vault]] con las condiciones de inicialización y reversión del submódulo.
- Actualizado [[ENT-project_config-001-proyecto-conocido]] con la recuperación de títulos en segundo plano.

## [2026-12-09] ingest | Finalización y borrado de sesiones del chat

- Actualizado [[FLU-agent_chat-001]] con el aviso de errores en segundo plano y el orden de detención, borrado y reapertura de sesiones en Desktop.


## [2026-12-09] ingest | Títulos de proyecto, ubicación y autenticación del Vault y avisos del chat

- Actualizada [[ENT-project_config-001-proyecto-conocido]] con la visualización del título de GitHub, el refresco en segundo plano por sesión y la tolerancia ante fallos de respuesta.
- Actualizadas [[FLU-knowledge_vault-002-vincular-mismo-repositorio]] y [[FLU-knowledge_vault-009-inicializar-vault]] con la creación y limpieza segura de carpetas en el repositorio de especificaciones y las cuatro opciones de ubicación del Vault.
- Actualizadas [[FLU-knowledge_vault-001-vincular-submodulo]], [[FLU-knowledge_vault-003-reconocer-estructura]] y [[FLU-knowledge_vault-008-guardar-en-git]] con la autenticación Git por operación mediante token de sesión para repositorios privados.
- Actualizada [[FLU-agent_chat-001-continuidad]] con las marcas, avisos en la aplicación y notificaciones del sistema en escritorio Linux para respuestas en segundo plano o sin foco.
- Todas las notas editadas tenían `revisado: false`; no se requirió añadir secciones de propuesta pendiente.