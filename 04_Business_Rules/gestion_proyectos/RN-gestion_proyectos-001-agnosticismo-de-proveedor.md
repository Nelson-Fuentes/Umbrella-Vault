---
id: RN-gestion_proyectos-001
tipo: regla
modulo: gestion_proyectos
titulo: Agnosticismo de proveedor
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
confianza: confirmado
spec: ""
relacionados: ["[[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]]", "[[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Agnosticismo de proveedor

## Condición
Toda vez que el sistema necesite leer o escribir estados, campos, issues/items, relaciones o prioridades de la metodología SDD Umbrella en una plataforma externa de gestión de proyectos.

## Resultado
La operación pasa siempre por una capa de abstracción (proveedor / adapter). Ninguna regla de negocio ni flujo de la metodología referencia directamente la API, el modelo de datos o la terminología de un proveedor concreto (por ejemplo, GitHub Projects). El proveedor activo se resuelve en tiempo de configuración, no de diseño.

## Excepciones
Ninguna. Es la regla fundacional del módulo: habilita que, a futuro, se sumen adapters para otros sistemas (Jira, un sistema propio) sin modificar las reglas existentes.

## Dónde se aplica
Todo el módulo [[MOD-gestion_proyectos]] y cualquier integración futura con un proveedor de gestión de proyectos.
