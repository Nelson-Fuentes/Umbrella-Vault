---
id: FLU-knowledge_vault-003-reconocer-estructura
tipo: flujo
modulo: knowledge_vault
titulo: Reconocer la estructura de un Vault existente
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/scan_structure.rs#execute
  - Umbrella-Core/src/modules/knowledge_vault/infrastructure/scanner.rs#LocalScanner
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/link_vault.rs#execute
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-001-vincular-submodulo]]", "[[FLU-knowledge_vault-004-aprobar-reglas]]"]
depende_de: []
actualizado: 2026-12-09
revisado: false
---

# Reconocer la estructura de un Vault existente

El reconocimiento cuenta las notas Markdown por carpeta principal y lee hasta 500 notas repartidas entre las carpetas. El resumen indica el alcance de la muestra, los estados y convenciones detectados, las rutas de las reglas y la presencia de `.obsidian/`. La lectura de un repositorio remoto se hace sobre una copia temporal, aplicando la autenticación por operación con el token de sesión descrita en [[FLU-knowledge_vault-001-vincular-submodulo]] cuando el repositorio es privado. Cancelar devuelve el resumen parcial y mantiene el proyecto sin vincular.

Al confirmar la vinculación, se vuelve a leer la estructura con los mismos candidatos a reglas del reconocimiento y se guarda el resumen fechado en la configuración del repositorio. La ruta de reglas sigue el orden de precedencia del editor. Si ningún candidato coincide, se elige el primer archivo de reglas detectado que no sea de agentes. Los archivos de agentes en la raíz del proyecto quedan fuera de los candidatos cuando el Vault ocupa esa raíz. Si no se detectaron reglas y el usuario lo elige, se crea `REGLAS.md` con estado `draft`, pendiente de aprobación.
