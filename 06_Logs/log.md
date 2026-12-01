# Log de la Base de Conocimiento — Umbrella

Bitácora append-only de operaciones (`ingest`, `query`, `lint`) sobre esta bóveda.

## [2026-12-01] ingest | Bootstrap inicial de la bóveda (Modelo Híbrido)
- Creada la estructura completa de carpetas (`00_Schema` a `06_Logs`) y el schema `LLM_WIKI_SCHEMA.md`.
- Creadas las 7 plantillas de nota (`modulo`, `regla`, `entidad`, `flujo`, `arquitectura`, `sintesis`, `indice`).
- Creados los índices de nivel superior (`index`, `IDX-Architecture`, `IDX-Modules`, `IDX-Business_Rules`, `IDX-Queries`) y el MOC, todos vacíos: el proyecto aún no tiene código fuente ni stack definido.
- No se ejecutó Graphify (Paso 1) ni el primer Ingest de código (Paso 4): no hay submódulo de código todavía. Pendiente para cuando exista.
- No se usó el plugin/metodología SDD Umbrella para este bootstrap, por decisión explícita del usuario.
