---
id: RN-identidad_visual-002
tipo: regla
modulo: identidad_visual
titulo: Uso incorrecto del isotipo
estado: vigente
fuente:
  - brand/BRAND.md
confianza: confirmado
spec: ""
relacionados: ["[[ENT-identidad_visual-001-isotipo]]"]
depende_de: []
actualizado: 2026-12-01
revisado: false
---
 
# Uso incorrecto del isotipo

## Condición
Toda vez que se vaya a modificar, recolorear o recomponer el isotipo fuera de sus archivos fuente (`brand/logo/*.svg`).

## Resultado
No está permitido:
- Recolorear la cúpula o el nodo fuera de la paleta definida en [[RN-identidad_visual-003-paleta-y-contraste]].
- Rotar el isotipo más allá de los -6° definidos, ni invertirlo en espejo.
- Separar el nodo del vástago, ni usar la cúpula sola sin el vástago (salvo en la versión simplificada de 24px o menos, que es la única variante sin vástago autorizada).
- Añadir sombras, degradados, contornos o efectos 3D — la marca es plana por diseño.
- Colocar el isotipo sobre fondos con contraste insuficiente (ver umbral de contraste en [[RN-identidad_visual-003-paleta-y-contraste]]).
- Estirar o deformar el isotipo de forma no proporcional.

## Excepciones
Ninguna. Un cambio de construcción del isotipo (color, ángulo, proporción) es un cambio de marca, no una excepción puntual: requiere actualizar `brand/BRAND.md` y los `.svg` de `brand/logo/`, y esta nota junto con ellos.

## Dónde se aplica
Cualquier interfaz o material que use [[ENT-identidad_visual-001-isotipo]].
