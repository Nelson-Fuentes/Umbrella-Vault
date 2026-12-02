---
id: ARQ-001
tipo: arquitectura
titulo: Capa de integración agnóstica a proveedor de gestión de proyectos
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
confianza: confirmado
spec: ""
relacionados: ["[[MOD-gestion_proyectos]]", "[[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Capa de integración agnóstica a proveedor de gestión de proyectos

## Capas
- **Núcleo de la metodología**: reglas de la metodología SDD Umbrella (issues, estados, prioridades, Impact Score, dependencias) expresadas en términos agnósticos, sin conocimiento de ningún proveedor concreto.
- **Capa de proveedor (adapter)**: una implementación por sistema externo ([[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]]), que traduce el núcleo al modelo de datos y a la API de ese sistema.
- **Proveedor activo**: hoy, GitHub Projects ([[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]]). Solo del lado del cliente: no hay backend propio todavía ([[RN-gestion_proyectos-003-alcance-solo-cliente]]).

## Flujo técnico
Implementado para el workspace de proyectos (spec 002, código en `Umbrella-Core/src/modules/workspace` y `Umbrella-Desktop/lib/modules/workspace`):
1. La UI de Flutter (Umbrella-Desktop) llama a los casos de uso de Umbrella-Core por `flutter_rust_bridge`.
2. Los casos de uso dependen de los contratos de dominio `GithubProjectsPort` (GitHub) y `ProjectsRegistryRepository` (registro local).
3. `GithubProjectRepository` combina ambos: resuelve el estado del proyecto con el registro interno y, al listar agregados, calcula la disponibilidad consultando GitHub ([[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]]).
4. El adapter de GitHub consulta la API GraphQL de ProjectsV2 y traduce sus errores (401, 403, 429) a errores de dominio ([[RN-gestion_proyectos-009-sesion-expirada-y-sin-permisos]]).
5. El registro local es SQLite (`projects_registry.sqlite3`), con escrituras transaccionales ([[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]).

Flujo de negocio: [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]].

## Integraciones externas
- **GitHub Projects** (API GraphQL de ProjectsV2 y `viewer`) — proveedor activo por defecto. Scopes: `read:user user:email project read:org`.
- **Jira** — proveedor planeado, sin adapter implementado.
- **Sistema propio** — proveedor planeado a futuro, sin definición técnica.
