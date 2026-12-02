---
id: IDX-Business_Rules-gestion_proyectos
tipo: indice
modulo: gestion_proyectos
actualizado: 2026-12-01
---

# Índice — Reglas de negocio: Gestión de proyectos

## Entidades
- [[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]] — Abstracción sobre el sistema externo de gestión de proyectos en uso.

## Reglas
- [[RN-gestion_proyectos-001-agnosticismo-de-proveedor]] — Toda la metodología pasa por la capa de abstracción; ninguna regla referencia un proveedor concreto.
- [[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]] — GitHub Projects es el proveedor activo mientras no haya otro adapter implementado.
- [[RN-gestion_proyectos-003-alcance-solo-cliente]] — Por ahora el sistema no tiene backend propio: consume el proveedor configurado directamente.
