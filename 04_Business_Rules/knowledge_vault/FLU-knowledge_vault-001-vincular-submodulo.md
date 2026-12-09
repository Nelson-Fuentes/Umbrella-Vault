---
id: FLU-knowledge_vault-001-vincular-submodulo
tipo: flujo
modulo: knowledge_vault
titulo: Vincular un Vault existente como submódulo
estado: vigente
fuente:
  - Umbrella-Core/src/modules/knowledge_vault/application/usecases/link_vault.rs#execute
  - Umbrella-Core/src/modules/knowledge_vault/infrastructure/adapters/git.rs#add_submodule
confianza: extraido
spec: "specs/005-configure-knowledge-vault/spec.md"
relacionados: ["[[MOD-knowledge_vault]]", "[[FLU-knowledge_vault-003-reconocer-estructura]]", "[[FLU-knowledge_vault-010-quitar-vault]]"]
depende_de: ["[[ENT-project_config-002-configuracion-del-proyecto]]"]
actualizado: 2026-12-09
revisado: false
---

# Vincular un Vault existente como submódulo

El usuario elige la URL y la carpeta de destino para el proyecto activo. Tras confirmar el [[FLU-knowledge_vault-003-reconocer-estructura|reconocimiento de la estructura]], Git agrega el submódulo y la configuración compartida guarda su ubicación. El vínculo queda como cambio local para que el usuario lo guarde con su flujo habitual.

Si falla el alta o el guardado, se restaura el estado previo de Git y se retira la copia que se acaba de crear. Si la reversión falla, se informa que quedaron cambios parciales. Un repositorio registrado como otro submódulo conserva su función y su carpeta.

Para repositorios privados, las operaciones de red de Git utilizan el token de la sesión del usuario, pasado por operación y sin guardarse de forma global. Esta autenticación se aplica únicamente a la URL del repositorio de la operación (convirtiendo a HTTPS las URLs SSH de ese repositorio). Si no hay sesión activa, no se reescribe ninguna URL y el error se informa de forma clara.
