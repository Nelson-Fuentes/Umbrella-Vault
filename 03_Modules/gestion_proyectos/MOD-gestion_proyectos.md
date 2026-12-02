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
relacionados: ["[[ARQ-001-capa-de-integracion-agnostica]]", "[[ENT-gestion_proyectos-002-proyecto-github]]", "[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]"]
depende_de: []
spec: "specs/002-manage-github-projects/spec.md"
actualizado: 2026-12-02
revisado: false
---

# Gestión de proyectos (adaptador SDD Umbrella)

## Responsabilidad de negocio
Adaptar la metodología SDD Umbrella a una plataforma de gestión de proyectos, operando por ahora solo del lado del cliente (sin backend propio). El módulo no implementa un proveedor de gestión de proyectos: consume el que esté configurado a través de una capa de abstracción, para poder cambiar de proveedor o sumar nuevos sin reescribir las reglas de la metodología.

Hoy el módulo también gestiona qué GitHub Projects del usuario están "agregados" a Umbrella. Puede listarlos en dos grupos (Agregados y Pendientes de agregar), agregar uno existente, crear uno nuevo en GitHub y quitar uno agregado. Quitar solo cambia el registro local, no el proyecto de GitHub.

## Entradas / Salidas
- Entradas: estados, campos, issues/items y relaciones del proveedor de gestión de proyectos configurado (hoy, GitHub Projects); el usuario autenticado; el registro local de proyectos agregados.
- Salidas: las operaciones de la metodología (issues `SP`/`PL`/`TK`, estados, prioridades, `Impact Score`, dependencias) traducidas al modelo del proveedor activo; el workspace de proyectos con sus dos grupos, búsqueda y paginación.

## Submódulos (código)
Sin notas de submódulo todavía. El código del workspace vive en:
- `Umbrella-Core/src/modules/workspace`: casos de uso, contratos, adapter de GitHub (GraphQL ProjectsV2) y registro SQLite.
- `Umbrella-Desktop/lib/modules/workspace`: pantalla de proyectos, tarjetas y diálogos de agregar, crear y quitar.

## Reglas y entidades
Ver [[IDX-Business_Rules-gestion_proyectos]]. Las reglas nuevas de la spec 002 son RN-004 a RN-011; RN-003 se corrigió por el registro local.

## Dependencias
- [[IDX-Business_Rules-gestion_proyectos]]
- Dependencia externa: API de GitHub (GraphQL ProjectsV2). No es una nota del Vault.

## Discrepancias abiertas (pendientes de decisión)
Hallazgos de la spec 002 que la implementación no cumple o que quedan sin validar. Se registran aquí y no se corrigen en la wiki:
- **FR-018 (renombrado)**: un GitHub Project agregado que se renombra en GitHub se muestra como `Disponible` con el nombre nuevo. La spec pide marcarlo como "no disponible". Ver [[RN-gestion_proyectos-010-proyecto-no-disponible-sin-acciones]].
- **FR-019 (paginación)**: la barra lateral descarga todas las páginas de los proyectos, en lugar de cargarlos por partes.
- **Configuración simulada**: la configuración de la metodología en GitHub no se aplica. Ver [[RN-gestion_proyectos-011-configuracion-umbrella-simulada]].
- **Permiso de administración**: el listado usa `viewerCanUpdate` como aproximación. Ver [[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]].
- **T053 (validación manual)**: la guía de validación de `quickstart.md` para las 4 historias de usuario y sus edge cases no está completa en `tasks.md`.
- **HomeScreen**: `home_screen.dart` queda inalcanzable. La ruta `/` existe en `Umbrella-Desktop/lib/app/router.dart`, pero su `redirect` siempre devuelve `/projects` (`?? '/projects'`), así que nunca renderiza la pantalla. Sus 2 pruebas golden fallan.
- **Submódulos**: no hay notas `MOD-gestion_proyectos-<submodulo>` para `Umbrella-Core` ni `Umbrella-Desktop`. Pendiente decidir si se crean.
