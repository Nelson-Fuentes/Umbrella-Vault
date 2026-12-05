---
id: RN-project_config-002-submodulos-directos
tipo: regla
modulo: project_config
titulo: Reconocimiento de submódulos directos
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/application/usecases/rescan_submodules.rs#scan
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]"]
depende_de: []
actualizado: 2026-12-04
revisado: false
---

# Reconocimiento de submódulos directos

El reconocimiento usa el `.gitmodules` raíz del repositorio de especificaciones. Se leen las declaraciones directas, incluidas las que usan rutas con varios segmentos. Volver a reconocer sustituye la lista del borrador y conserva el workflow.

Un submódulo de GitHub se puede seleccionar con **Usar como Vault**. Sigue en la lista con la insignia **Vault del proyecto** si coinciden el propietario y el nombre del repositorio.
