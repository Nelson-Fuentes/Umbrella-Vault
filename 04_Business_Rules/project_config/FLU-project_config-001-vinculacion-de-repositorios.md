---
id: FLU-project_config-001-vinculacion-de-repositorios
tipo: flujo
modulo: project_config
titulo: Vinculación de repositorios
estado: vigente
fuente:
  - Umbrella-Core/src/modules/project_config/application/usecases/link_or_create_repository.rs#ProjectConfigService
  - Umbrella-Core/src/modules/project_config/application/usecases/setup_project.rs#ProjectConfigService
  - Umbrella-Desktop/lib/app/router.dart
confianza: extraido
spec: "specs/003-project-configuration/spec.md"
relacionados: ["[[MOD-project_config]]", "[[FLU-gestion_proyectos-001-ciclo-de-vida-de-un-proyecto]]"]
depende_de: []
actualizado: 2026-12-05
revisado: false
---

# Vinculación de repositorios

«Agregados» muestra los mismos proyectos del selector «Proyecto activo». El botón «+» de un GitHub Project pendiente y «Crear proyecto nuevo» abren este asistente con el identificador de GitHub. «Agregar proyecto» en el sidebar abre el asistente sin identificador.

Abrir un proyecto ya agregado lleva a «Vista general». El acceso «Configurar» de su tarjeta abre directamente la configuración.

Seleccionar un repositorio existente requiere permisos de administración. Crear o publicar usa visibilidad privada por defecto. En una publicación local, el vínculo se registra tras subir el historial. Sustituir un vínculo desde la configuración requiere confirmación.

Al vincular un repositorio local, se puede escribir la ruta o usar «Buscar carpeta» para seleccionarla. Umbrella inspecciona la ruta al continuar.

Crear o publicar un repositorio ejecuta esa operación al confirmar el diálogo. Para un repositorio remoto, el asistente propone la última carpeta contenedora, pide el nombre de destino y activa por defecto el clonado de submódulos. Si el destino es un clon del mismo repositorio, ofrece usarlo. Una carpeta local elegida se utiliza directamente.

Git clona el repositorio principal en segundo plano y luego inicializa los submódulos directos por separado. Si falla el principal, el proyecto permanece pendiente. Si falla un submódulo, el asistente muestra su nombre y una causa saneada y pide continuar sin él o cancelar. Cancelar el clonado limpia su carpeta temporal y conserva la carpeta preexistente. Al reutilizar un clon, la casilla de submódulos inicializa los que falten y preserva los cambios locales.

Tras resolver el destino, el asistente ofrece el Vault opcional, revisa los submódulos locales y permite editar el workflow. **Guardar configuración** aplica el borrador y registra localmente la asociación opcional. Si falta el archivo de configuración en la copia local, intenta actualizarla mediante fast-forward sin tocar cambios locales. Si no puede, avisa y conserva el alta. Los repositorios ya creados o publicados y los clones completados se conservan al cancelar el asistente.
