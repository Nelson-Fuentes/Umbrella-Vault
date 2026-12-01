---
id: IDX-Schema
tipo: indice
actualizado: 2026-12-01
---

# LLM Wiki Schema — Umbrella

Reglas de estructura y mantenimiento de la wiki. Todo agente que lea o escriba en la bóveda las sigue.

## 1. Propósito y límites
- La wiki es la memoria del proyecto: lógica de negocio, entidades, flujos, arquitectura y responsabilidades de módulos.
- NO contiene especificaciones (HU, planes, tareas). Viven en este mismo repositorio (raíz `Umbrella-Specification`) y se enlazan con el campo `spec`.
- Fuentes raw (solo lectura): el código del repositorio (aún no existe) y el repositorio de especificaciones.
- Si el código y una nota se contradicen, manda el código: la nota se corrige o se marca para revisión.

## 2. Granularidad
- **Una idea por nota.** Cada regla, entidad, flujo o submódulo es una nota. Si una nota trata dos ideas, se divide.
- **Todo pertenece a un módulo.** Las notas de `03_`, `04_` y `05_` viven en `<carpeta>/<modulo>/`. Lo que aplica a varios módulos va en `<carpeta>/_transversal/`.
- **Aislamiento.** Al trabajar en el módulo J se leen solo notas de J. Una nota del módulo M se abre únicamente si una nota de J la enlaza explícitamente, y se abre solo esa nota, no el índice ni el resto de M.
- **Dependencias explícitas.** Si el código de J depende de M, la nota de J enlaza a la nota concreta de M en `depende_de`.
- **Índices en cascada, sin contenido.** `index` → `IDX-<carpeta>` → `IDX-<carpeta>-<modulo>` (en `03_Modules`, el hub `MOD-<modulo>`) → nota. Los índices solo listan enlaces con un resumen de una línea.

## 3. Tipos de nota

| tipo | Ubicación | ID | Contenido |
|---|---|---|---|
| modulo | `03_Modules/<modulo>/` | `MOD-<modulo>` (hub) · `MOD-<modulo>-<submodulo>` | Responsabilidad de negocio, entradas/salidas, dependencias. El hub enlaza a sus submódulos y a `IDX-Business_Rules-<modulo>` / `IDX-Queries-<modulo>` |
| regla | `04_Business_Rules/<modulo>/` | `RN-<modulo>-NNN` | Una regla: condición, resultado, excepciones, dónde se aplica |
| entidad | `04_Business_Rules/<modulo>/` | `ENT-<modulo>-NNN` | Concepto del dominio: campos clave, estados, ciclo de vida, validaciones |
| flujo | `04_Business_Rules/<modulo>/` | `FLU-<modulo>-NNN` | Proceso de negocio paso a paso; enlaza a las reglas que intervienen |
| sintesis | `05_Queries_and_Syntheses/<modulo>/` | `SIN-<modulo>-NNN` | Respuesta o análisis valioso surgido de una consulta |
| arquitectura | `02_Architecture/` | `ARQ-NNN` | Capas, flujos técnicos, integraciones externas |
| indice | Cada carpeta y subcarpeta | `IDX-<carpeta>` · `IDX-<carpeta>-<modulo>` | Solo enlaces + resumen de una línea |

- `<modulo>`: clave corta en minúsculas (`ventas`) o `_transversal`.
- Archivo: `<ID>-<slug>.md` (ej.: `RN-ventas-007-descuento-maximo.md`). Hubs e índices no llevan slug.
- Numeración correlativa por tipo y módulo; los números nunca se reutilizan.
- Los nombres de archivo son únicos en toda la bóveda, para que ningún `[[enlace]]` sea ambiguo.

## 4. Front-matter

Notas de contenido:

```yaml
---
id: RN-ventas-007
tipo: regla                  # modulo | regla | entidad | flujo | arquitectura | sintesis
modulo: ventas               # clave o _transversal (no aplica a arquitectura)
titulo: Descuento máximo por cliente
estado: vigente              # vigente | obsoleto
fuente:                      # al menos una: archivo#símbolo
  - src/ventas/descuentos.js#calcularDescuento
confianza: extraido          # extraido | inferido | confirmado
spec: ""                     # enlace a la spec relacionada (opcional)
relacionados: ["[[ENT-ventas-001-pedido]]"]            # mismo módulo
depende_de: ["[[ENT-clientes-002-categoria-cliente]]"] # notas concretas de OTROS módulos
actualizado: 2026-12-01
revisado: false              # true = validada por un humano
---
```

Índices: solo `id`, `tipo: indice`, `modulo` (si aplica) y `actualizado`.

`confianza`:
- `extraido`: explícito en el código citado en `fuente`.
- `inferido`: deducido sin evidencia directa; la nota explica el razonamiento en `## Supuestos`.
- `confirmado`: validado por un humano. Solo un humano asigna este valor.

## 5. Escritura
- Enlaces con el nombre completo del archivo: `[[RN-ventas-007-descuento-maximo]]`.
- Toda nota aparece en el índice de su submódulo; todo índice de submódulo, en el de su carpeta; todo índice de carpeta, en `index`.
- Lenguaje de negocio primero, detalle técnico después.
- No copiar bloques largos de código: citar `archivo#símbolo`.
- Cada término del dominio se usa con el mismo nombre que su nota `ENT-`.

## 6. Protección
- Las notas con `revisado: true` no se sobrescriben. Si deben cambiar, se añade al final `## Propuesta de cambio (pendiente)` con fecha, motivo y fuente, y se registra en el log.
- Ninguna nota se borra: si deja de aplicar, pasa a `estado: obsoleto` e indica qué la reemplaza.

## 7. Operaciones

### Ruta de lectura (todas las operaciones)
1. `01_Index/index.md` → carpeta.
2. `IDX-<carpeta>` → módulo.
3. `IDX-<carpeta>-<modulo>` (o el hub `MOD-<modulo>`) → notas.
4. Abre solo esas notas. Sigue un enlace a otro módulo solo si la nota que lees lo contiene y es relevante para la tarea.

### Ingest — absorber una fuente
Cuándo: al terminar una tarea que cambie reglas de negocio, entidades, flujos, integraciones o la responsabilidad de un módulo; o a pedido del humano.
1. Identifica qué cambió (diff, archivos tocados o fuente indicada) y a qué módulo pertenece.
2. Sigue la ruta de lectura hasta las notas afectadas.
3. Actualiza las notas (respetando la protección) o crea notas nuevas con su plantilla, una idea por nota, en la subcarpeta del módulo.
4. Actualiza `relacionados` y `depende_de` en ambos sentidos.
5. Actualiza los índices de abajo hacia arriba: submódulo → carpeta (solo si hay un módulo nuevo) → `index` (solo si hay una carpeta nueva). Actualiza el MOC si cambiaron las dependencias entre módulos.
6. Registra la operación en el log.

### Query — responder desde la wiki
1. Sigue la ruta de lectura hasta las notas relevantes.
2. Para ubicar código: `graphify-out/GRAPH_REPORT.md` o `graphify query "<pregunta>"` (una vez exista código y el grafo esté generado).
3. Responde citando notas (`[[ID]]`) y fuentes de código.
4. Si la respuesta tiene valor duradero, guárdala como `SIN-<modulo>-NNN`, enlázala en su índice y regístrala en el log.

### Lint — salud de la wiki
Cuándo: a pedido del humano y después de cada Ingest grande. Revisa:
- Enlaces rotos y notas huérfanas o ausentes del índice de su submódulo.
- Índices incompletos en cualquier nivel, o con contenido que no sea una lista de enlaces.
- Notas fuera de la carpeta de su módulo, o con `modulo` que no coincide con su carpeta.
- Notas que tratan más de una idea.
- Menciones a otro módulo sin enlace en `depende_de`.
- Front-matter incompleto o con valores no permitidos.
- Contradicciones entre notas, o entre una nota y el código de su `fuente`.
- Fuentes que ya no existen (archivo o símbolo renombrado o borrado).
- Conceptos mencionados sin nota propia.
- Notas `inferido` con más de 30 días sin revisión.

Corrige automáticamente solo lo mecánico (enlaces, índices, front-matter) en notas con `revisado: false`; el resto se reporta. Registra el Lint en el log.

## 8. Formato de los índices
- `index`: `- [[IDX-Business_Rules]] — Reglas, entidades y flujos de negocio, por módulo.`
- `IDX-<carpeta>`: `- [[IDX-Business_Rules-ventas]] — Precios, descuentos y cierre de venta.`
- `IDX-<carpeta>-<modulo>`: agrupado por tipo (reglas, entidades, flujos).
  `- [[RN-ventas-007-descuento-maximo]] — Tope de descuento según categoría de cliente.`

## 9. Formato del log
Append-only. Encabezado exacto por operación:
`## [AAAA-MM-DD] ingest | <título breve>` (operación: `ingest`, `query` o `lint`),
seguido de 1 a 5 viñetas: notas creadas, actualizadas, propuestas pendientes y hallazgos.
