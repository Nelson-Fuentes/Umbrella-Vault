---
id: ENT-gestion_proyectos-001
tipo: entidad
modulo: gestion_proyectos
titulo: Proveedor de gestión de proyectos
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
confianza: confirmado
spec: ""
relacionados: ["[[RN-gestion_proyectos-001-agnosticismo-de-proveedor]]", "[[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Proveedor de gestión de proyectos

## Descripción
Abstracción (adapter) sobre un sistema externo de gestión de proyectos. Traduce el modelo de la metodología SDD Umbrella (issues `SP`/`PL`/`TK`, Status, Priority, Estimate, Impact Score, dependencias) al modelo propio de cada sistema concreto.

## Campos clave
- `clave`: identificador corto del proveedor (ej.: `github_projects`, `jira`).
- `activo`: si es el proveedor en uso actualmente (hoy, uno solo a la vez).
- `capacidades`: qué conceptos de la metodología soporta de forma nativa y cuáles requiere emular.

## Estados / Ciclo de vida
- **Planeado**: proveedor identificado como objetivo futuro, sin adapter implementado (ej.: Jira, sistema propio).
- **Implementado**: adapter construido pero no necesariamente activo.
- **Activo**: proveedor configurado y en uso (hoy, GitHub Projects).

## Validaciones
- Solo puede haber un proveedor `activo` a la vez, mientras el sistema opere solo del lado del cliente.
- Ningún módulo de negocio de la metodología accede a un proveedor fuera de esta entidad.

## Proveedores conocidos
- `github_projects` — **Activo**. Proveedor por defecto ([[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]]). Adapter implementado en `Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs` (GraphQL de ProjectsV2). La configuración de la metodología en GitHub sigue simulada ([[RN-gestion_proyectos-011-configuracion-umbrella-simulada]]).
- `jira` — Planeado.
- Sistema propio — Planeado, sin definición técnica aún.
