---
id: RN-gestion_proyectos-009
tipo: regla
modulo: gestion_proyectos
titulo: Token revocado expira la sesión; un 403 es falta de permisos
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/github_projects_graphql_datasource.rs
  - Umbrella-Core/src/modules/workspace/infrastructure/adapters/github_projects_adapter.rs#from
  - Umbrella-Core/src/modules/authentication/infrastructure/config/github_config.rs
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[RN-gestion_proyectos-004-candidatos-con-permiso-de-administracion]]"]
depende_de: []
actualizado: 2026-12-02
revisado: false
---

# Token revocado expira la sesión; un 403 es falta de permisos

## Condición
Una llamada a la API de GitHub Projects devuelve un error de autenticación o de permisos.

## Resultado
- Token ausente o revocado (HTTP 401): se traduce a `Unauthenticated` y la sesión expira.
- HTTP 403 sin límite de uso: se traduce a `SinPermisos`. El proyecto no cambia de estado.
- HTTP 403 con cabecera `Retry-After` o cuota agotada, o HTTP 429: se traduce a `ErrorConexion`.

Los scopes que la app pide a GitHub son `read:user user:email project read:org`.

## Excepciones
- Ninguna en el código actual.

## Dónde se aplica
- Todas las llamadas de listar, resolver, crear y agregar.

## Supuestos
- La expiración de la sesión se hace en la capa de autenticación. Este módulo solo traduce el error.
