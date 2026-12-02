---
id: RN-gestion_proyectos-003
tipo: regla
modulo: gestion_proyectos
titulo: Alcance actual limitado al lado cliente
estado: vigente
fuente:
  - decisión de producto (usuario, 2026-12-01)
  - Umbrella-Core/src/bootstrap.rs
confianza: confirmado
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Alcance actual limitado al lado cliente

## Condición
En el estado actual del proyecto.

## Resultado
El sistema no incluye un backend propio: opera consumiendo directamente el proveedor de gestión de proyectos configurado (hoy, GitHub Projects) a través de la capa de abstracción. No expone una API propia.

Único dato propio que persiste: el registro local de proyectos agregados, en un archivo SQLite del directorio de datos de la aplicación ([[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]). Corrige la versión anterior de esta nota, que decía que no persistía datos propios (2026-12-02, según el código de la spec 002).

## Excepciones
Deja de aplicar si el proyecto decide incorporar un backend propio (por ejemplo, para habilitar un proveedor propio de gestión de proyectos). Esa decisión requeriría una nueva nota que reemplace o actualice esta.

## Dónde se aplica
Todo el módulo [[MOD-gestion_proyectos]] mientras no se defina un backend propio.
