---
id: IDX-Business_Rules-gestion_proyectos
tipo: indice
modulo: gestion_proyectos
actualizado: 2026-12-05
---

# Índice — Reglas de negocio: Gestión de proyectos

## Entidades
- [[ENT-gestion_proyectos-001-proveedor-de-gestion-de-proyectos]] — Abstracción sobre el sistema externo de gestión de proyectos en uso.
- [[ENT-gestion_proyectos-002-proyecto-github]] — GitHub Project tal como lo muestra el workspace: estado (pendiente/agregado) y disponibilidad.
- [[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]] — Registro local en SQLite que decide qué proyectos están agregados.

## Reglas
- [[RN-gestion_proyectos-001-agnosticismo-de-proveedor]] — Toda la metodología pasa por la capa de abstracción; ninguna regla referencia un proveedor concreto.
- [[RN-gestion_proyectos-002-github-projects-proveedor-por-defecto]] — GitHub Projects es el proveedor activo mientras no haya otro adapter implementado.
- [[RN-gestion_proyectos-003-alcance-solo-cliente]] — Sin backend propio: consume el proveedor directamente y solo persiste el registro local de agregados.
- [[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]] — Solo se listan como candidatos los GitHub Projects que el usuario puede administrar.
- [[RN-gestion_proyectos-005-registro-interno-define-agregado]] — El registro interno, no GitHub, decide si un proyecto está agregado.
- [[RN-gestion_proyectos-006-quitar-solo-registro-local]] — Quitar un proyecto solo cambia el registro local; no modifica GitHub.
- [[RN-gestion_proyectos-007-titulo-unico-por-propietario]] — El título de un proyecto nuevo es único por propietario, sin distinguir mayúsculas.
- [[RN-gestion_proyectos-008-ultima-escritura-gana]] — Última escritura gana; una acción ya aplicada es no-op sin error.
- [[RN-gestion_proyectos-009-sesion-expirada-y-sin-permisos]] — Un 401 expira la sesión; un 403 es falta de permisos.
- [[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]] — Un proyecto agregado que GitHub ya no resuelve queda "No disponible" sin acciones.
- [[RN-gestion_proyectos-011-configuracion-umbrella-simulada]] — La configuración de la metodología en GitHub está simulada; no se escribe nada en GitHub.
- [[RN-gestion_proyectos-012-tablero-activo]] — Un tablero agregado activo por proyecto Umbrella, guardado en local.

## Flujos
- [[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]] — Listar, agregar, crear, quitar y reagregar un GitHub Project.
