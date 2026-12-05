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
relacionados: ["[[ENT-gestion_proyectos-002-proyecto-github]]", "[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]", "[[RN-gestion_proyectos-006-quitar-solo-registro-local]]", "[[RN-gestion_proyectos-007-titulo-unico-por-propietario]]", "[[RN-gestion_proyectos-008-ultima-escritura-gana]]", "[[RN-gestion_proyectos-011-configuracion-umbrella-simulada]]", "[[FLU-project_config-001-vinculacion-de-repositorios]]", "[[RN-gestion_proyectos-012-tablero-activo]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Ciclo de vida de un GitHub Project en Umbrella

## Pasos
1. **Listar**. «Agregados» muestra repositorios Umbrella conocidos. «Pendientes de agregar» muestra GitHub Projects administrables que todavía carecen de asociación local. Se conservan la búsqueda y la paginación.
2. **Agregar**. El botón «+» verifica permisos y abre [[FLU-project_config-001-vinculacion-de-repositorios]] con el identificador del GitHub Project.
3. **Crear**. Umbrella valida el título, crea el GitHub Project y abre el mismo asistente. Hasta guardar, el GitHub Project sigue pendiente.
4. **Guardar**. El asistente registra el repositorio y su asociación en una transacción local. La vista se refresca al regresar. Cancelar conserva el estado pendiente.
5. **Quitar**. El usuario confirma «Quitar de Umbrella» en «Agregados». La transacción quita el repositorio conocido y su asociación del registro local. El tablero administrable reaparece en pendientes al actualizar el listado, según [[RN-gestion_proyectos-006-quitar-solo-registro-local]].

## Reglas que intervienen
[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]], [[RN-gestion_proyectos-005-registro-interno-define-agregado]], [[RN-gestion_proyectos-006-quitar-solo-registro-local]], [[RN-gestion_proyectos-007-titulo-unico-por-propietario]], [[RN-gestion_proyectos-008-ultima-escritura-gana]], [[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]], [[RN-gestion_proyectos-011-configuracion-umbrella-simulada]].

## Errores
- Sin permiso de administración (403): el proyecto no cambia de estado.
- Error de conexión: el proyecto no cambia de estado.
- Token revocado (401): la sesión expira ([[RN-gestion_proyectos-009-sesion-expirada-y-sin-permisos]]).
