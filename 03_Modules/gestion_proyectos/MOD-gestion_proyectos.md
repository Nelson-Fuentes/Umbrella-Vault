---
id: MOD-gestion_proyectos
tipo: modulo
modulo: gestion_proyectos
titulo: Gestión de proyectos (adaptador SDD Umbrella)
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
confianza: confirmado
spec: ""
relacionados: ["[[ARQ-001-capa-de-integracion-agnostica]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---

# Gestión de proyectos (adaptador SDD Umbrella)

## Responsabilidad de negocio
Adaptar la metodología SDD Umbrella a una plataforma de gestión de proyectos, operando por ahora solo del lado del cliente (sin backend propio). El módulo no implementa un proveedor de gestión de proyectos: consume el que esté configurado a través de una capa de abstracción, para poder cambiar de proveedor o sumar nuevos sin reescribir las reglas de la metodología.

## Entradas / Salidas
- Entradas: estados, campos, issues/items y relaciones del proveedor de gestión de proyectos configurado (hoy, GitHub Projects).
- Salidas: las operaciones de la metodología (issues `SP`/`PL`/`TK`, estados, prioridades, `Impact Score`, dependencias) traducidas al modelo del proveedor activo.

## Submódulos
Pendiente: aún no hay submódulos definidos (no hay código ni adapters implementados todavía).

## Dependencias
- [[IDX-Business_Rules-gestion_proyectos]]
