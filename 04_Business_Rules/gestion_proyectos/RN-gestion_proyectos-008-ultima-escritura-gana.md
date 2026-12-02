---
id: RN-gestion_proyectos-008
tipo: regla
modulo: gestion_proyectos
titulo: Última escritura gana, con no-op si la acción ya está aplicada
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/sqlite_registry_datasource.rs#apply
  - Umbrella-Core/src/modules/workspace/application/usecases/add_project.rs
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[RN-gestion_proyectos-005-registro-interno-define-agregado]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Última escritura gana, con no-op si la acción ya está aplicada

## Condición
Dos sesiones o pestañas del mismo usuario agregan o quitan el mismo proyecto casi al mismo tiempo.

## Resultado
Cada escritura lee el `last_operation` vigente dentro de la misma transacción. Si ya coincide con la operación pedida, responde no-op con el estado actual, sin error. Si no coincide, aplica la operación. Gana la última que termina con éxito.

## Excepciones
- Ninguna.

## Dónde se aplica
- Agregar un proyecto.
- Quitar un proyecto.

## Supuestos
- Ninguna.
