---
id: FLU-gestion_proyectos-001
tipo: flujo
modulo: gestion_proyectos
titulo: Ciclo de vida de un GitHub Project en Umbrella
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/application/usecases/add_project.rs
  - Umbrella-Core/src/modules/workspace/application/usecases/create_project.rs
  - Umbrella-Core/src/modules/workspace/application/usecases/remove_project.rs
  - Umbrella-Core/src/modules/workspace/infrastructure/repositories/github_project_repository.rs
  - Umbrella-Desktop/lib/modules/workspace/infrastructure/views/projects_workspace_screen.dart
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-002-proyecto-github]]", "[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]", "[[RN-gestion_proyectos-006-quitar-solo-registro-local]]", "[[RN-gestion_proyectos-007-titulo-unico-por-propietario]]", "[[RN-gestion_proyectos-008-ultima-escritura-gana]]", "[[RN-gestion_proyectos-011-configuracion-umbrella-simulada]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Ciclo de vida de un GitHub Project en Umbrella

## Pasos
1. **Listar**: el workspace pide los GitHub Projects que el usuario puede administrar, en dos grupos, "Agregados" y "Pendientes de agregar". Cada grupo se pide por páginas y se filtra por título ([[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]], [[RN-gestion_proyectos-005-registro-interno-define-agregado]]).
2. **Agregar** (pendiente → agregado): el usuario confirma en el modal de configuración. Umbrella aplica la configuración, que hoy es simulada ([[RN-gestion_proyectos-011-configuracion-umbrella-simulada]]), y registra el proyecto como `agregar` ([[RN-gestion_proyectos-008-ultima-escritura-gana]]).
3. **Crear** (sin proyecto → agregado): Umbrella valida el título ([[RN-gestion_proyectos-007-titulo-unico-por-propietario]]), crea el GitHub Project en GitHub, aplica la misma configuración simulada y lo registra como `agregar`.
4. **Quitar** (agregado → pendiente): el usuario confirma. Umbrella marca el registro como `quitar`. No llama a GitHub ([[RN-gestion_proyectos-006-quitar-solo-registro-local]]).
5. **Reagregar**: el proyecto vuelve a aparecer como pendiente y el paso 2 aplica de nuevo la configuración simulada.

## Reglas que intervienen
[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]], [[RN-gestion_proyectos-005-registro-interno-define-agregado]], [[RN-gestion_proyectos-006-quitar-solo-registro-local]], [[RN-gestion_proyectos-007-titulo-unico-por-propietario]], [[RN-gestion_proyectos-008-ultima-escritura-gana]], [[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]], [[RN-gestion_proyectos-011-configuracion-umbrella-simulada]].

## Errores
- Sin permiso de administración (403): el proyecto no cambia de estado.
- Error de conexión: el proyecto no cambia de estado.
- Token revocado (401): la sesión expira ([[RN-gestion_proyectos-009-sesion-expirada-y-sin-permisos]]).
