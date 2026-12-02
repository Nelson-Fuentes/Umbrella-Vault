---
id: RN-gestion_proyectos-002
tipo: regla
modulo: gestion_proyectos
titulo: GitHub Projects como proveedor por defecto
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
confianza: confirmado
spec: ""
relacionados: ["[[RN-gestion_proyectos-001-agnosticismo-de-proveedor]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# GitHub Projects como proveedor por defecto

## Condición
Mientras no exista ningún otro adapter de proveedor implementado y configurado.

## Resultado
GitHub Projects es el proveedor activo único del sistema. Toda la configuración inicial (campos de Status, Priority, Estimate, Impact Score, etiquetas) asume el modelo de GitHub Projects descrito en la metodología SDD Umbrella.

## Excepciones
Cuando se implemente y configure un adapter adicional (por ejemplo, para Jira o un sistema propio), esta regla deja de ser excluyente: GitHub Projects pasa a ser uno de los proveedores soportados, no el único.

## Dónde se aplica
Configuración inicial del módulo [[MOD-gestion_proyectos]] y de la capa de integración [[ARQ-001-capa-de-integracion-agnostica]].
