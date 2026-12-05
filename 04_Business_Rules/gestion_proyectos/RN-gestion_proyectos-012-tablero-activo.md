---
id: RN-gestion_proyectos-012
tipo: regla
modulo: gestion_proyectos
titulo: Tablero activo
estado: vigente
fuente:
  - Umbrella-Core/src/modules/workspace/infrastructure/datasources/sqlite_registry_datasource.rs#set_active_board
  - Umbrella-Desktop/lib/modules/workspace/infrastructure/views/projects_workspace_screen.dart
confianza: extraido
spec: "specs/002-manage-github-projects/spec.md"
relacionados: ["[[ENT-gestion_proyectos-003-registro-de-proyectos-agregados]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]"]
depende_de: ["[[ENT-project_config-001-proyecto-conocido]]"]
actualizado: 2026-12-05
revisado: false
---

# Tablero activo

> **Actualización 2026-12-05:** la app Desktop ya no ofrece tablero activo ni Quitar. «Agregados» muestra solo los proyectos de «Proyecto activo»; elegir uno lo activa y abre su configuración. Core y SQLite conservan estas operaciones, sin consumidor en Desktop. Lo siguiente es histórico.

## Condición
El usuario elige un GitHub Project agregado: en el sidebar, en su tarjeta o con **Configurar**. También cuando termina de agregarlo o crearlo.

## Resultado
Ese tablero queda como activo y se marca como «Activo». Hay como máximo uno por proyecto Umbrella. Es independiente del selector «Proyecto activo» (el repositorio de especificaciones). El cuadro «Proyecto activo» muestra el repositorio y, debajo, el título del tablero activo. Al elegirlo (sidebar, tarjeta, **Configurar**, alta o creación) se abre la ventana del proyecto, hoy la de configuración; sin repositorio activo, se abre su alta.

La selección se guarda en SQLite local y se recupera al reiniciar o volver al proyecto. No se escribe en GitHub ni en `.umbrella/config.json`.

## Excepciones
- Los proyectos pendientes no se pueden activar.
- Quitar el tablero activo borra la selección.
- Un error al leer o guardar se informa sin bloquear la lista.
