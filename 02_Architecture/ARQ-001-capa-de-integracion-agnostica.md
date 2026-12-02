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
Pendiente de detalle técnico: aún no hay código ni stack definido. Esta nota fija la decisión de arquitectura (agnosticismo por capa de adapter); el cómo se implementa se documenta cuando exista código, siguiendo el protocolo de Ingest del schema.

## Integraciones externas
- **GitHub Projects** — proveedor activo por defecto.
- **Jira** — proveedor planeado, sin adapter implementado.
- **Sistema propio** — proveedor planeado a futuro, sin definición técnica.
