---
id: ENT-project_config-001-proyecto-conocido
tipo: entidad
modulo: project_config
titulo: Proyecto Umbrella conocido
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/domain/entities/known_umbrella_project.rs#KnownUmbrellaProject
  - Umbrella-Desktop/rust/src/api/project_config.rs#list_known_projects
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[MOD-project_config]]", "[[RN-gestion_proyectos-006-quitar-solo-registro-local]]"]
depende_de: []
actualizado: 2026-12-09
revisado: false
---

# Proyecto Umbrella conocido

Registro local del repositorio de especificaciones con su ruta local opcional y fecha de última apertura. Cambiar de proyecto actualiza la selección de forma atómica. SQLite garantiza que haya como máximo un proyecto activo.

Al guardar el alta, SQLite registra el repositorio y su asociación opcional con un GitHub Project en una transacción. La ruta local corresponde al clon completado o al repositorio local utilizado. La asociación se mantiene en [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]].

El selector muestra «sin configurar» cuando la consulta del proyecto confirma que falta su configuración o está incompleta. Una consulta fallida deja el estado desconocido y el selector disponible.

La lista devuelve los títulos guardados localmente. Para registros anteriores que tienen un GitHub Project asociado y carecen de título, la aplicación intenta completarlo en segundo plano una vez por sesión de la aplicación. El título recuperado aparece al volver a listar.

«Quitar de Umbrella» elimina el registro y sus asociaciones en una sola transacción (FR-038). Al quitar el activo, la selección queda vacía y la vista de configuración vuelve a `/projects`. La tarjeta, la barra lateral y «Proyecto activo» comparten el registro actualizado. Si falla la transacción, se conserva el registro y se muestra un error.
