---
id: ENT-gestion_proyectos-002
tipo: entidad
modulo: gestion_proyectos
titulo: Proyecto de GitHub en Umbrella
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/domain/entities/project.rs
  - Umbrella-Core/src/modules/workspace/domain/enums/project_status.rs
  - Umbrella-Core/src/modules/workspace/domain/enums/availability.rs
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs#registered_project
  - Umbrella-Desktop/lib/modules/workspace/domain/entities/project.dart
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]", "[[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Proyecto de GitHub en Umbrella

## Descripción
Un GitHub Project (tablero ProjectV2 de GitHub, no un repositorio de código) tal como lo muestra el workspace de Umbrella. Combina lo que informa GitHub (título, propietario, número, visibilidad, enlace) con lo que decide el registro interno de Umbrella (estado y fecha de agregado).

## Campos clave
- `node_id`: identificador estable de GitHub; clave de correlación con el registro interno.
- `title`, `owner` (usuario u organización), `number`, `visibility` (`publico` | `privado`), `html_url`.
- `status`: `PendienteDeAgregar` | `Agregado`. Lo decide el registro interno, no GitHub.
- `availability`: `Disponible` | `NoDisponible`. Solo aplica a proyectos `Agregado`.
- `added_at`: presente solo cuando el estado es `Agregado`.

## Estados / Ciclo de vida
- **PendienteDeAgregar**: existe en GitHub, el usuario puede administrarlo y no tiene registro vigente en Umbrella. Ver [[RN-gestion_proyectos-005-registro-interno-define-agregado]].
- **Agregado**: tiene registro vigente en Umbrella. Si GitHub ya no lo resuelve, se muestra con `availability = NoDisponible` ([[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]]).
- Transiciones: `PendienteDeAgregar → Agregado` por agregar o crear; `Agregado → PendienteDeAgregar` por quitar. Detalle en [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]].

## Validaciones
- Solo aparece como candidato un proyecto que el usuario puede administrar ([[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]]).
- Un proyecto `NoDisponible` no permite acciones ni enlace a GitHub.

## Supuestos
- Ninguna. Los estados y la disponibilidad salen del código citado.
