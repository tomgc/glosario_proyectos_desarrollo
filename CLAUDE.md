# CLAUDE.md — glosario_proyectos_desarrollo

## Descripción

Glosario personal de términos de desarrollo de software, inteligencia
artificial y datos, publicado en GitHub Pages. Cada entrada tiene una
definición general, una definición técnica y contexto de uso real en la
cartera de proyectos cuando aplica.

## Stack tecnológico

Documentación pura: Markdown y un HTML autocontenido (CSS y JavaScript
embebidos, sin dependencias externas). Sin pipeline de datos, sin R.
Publicación por GitHub Pages desde la raíz del repositorio.

## Estructura de archivos relevantes

- `glosario_desarrollo.md`: fuente en Markdown (documento original).
- `index.html`: versión navegable que sirve GitHub Pages. Autocontenida.
- `cola_pendientes.md`: términos propuestos en espera de lote, más el
  log de lotes procesados.
- `50_documentacion/cierres/AAAAMMDD_cierre.md`: cierre liviano por
  sesión (protocolo BIBLIOTECA, no traspasos completos).
- `README.md`: descripción pública y flujo de actualización.

## Convenciones del proyecto

- **Par sincronizado obligatorio:** cada cambio en `glosario_desarrollo.md`
  se replica en `index.html` en el mismo commit. Nunca uno sin el otro.
- **Orden alfabético** de términos dentro de cada categoría y de
  categorías entre sí, en ambos archivos (en el `.html` incluye el link
  del `<nav>` lateral).
- **Formato de entrada fijo:** `General`, `Técnica` y, solo si hay uso
  real documentado en el repositorio, `Contexto`. No se inventa contexto.
- **Sin ALLCAPS:** ninguna etiqueta ni encabezado en mayúscula sostenida
  salvo siglas. Verificar con `grep -n "text-transform" index.html` que
  no aparezca `uppercase`.
- **Cambios quirúrgicos:** un lote solo toca sus propios términos; los
  términos previos no se modifican ni se mueven de categoría.
- Sesión tipo BIBLIOTECA: cierre liviano en `50_documentacion/cierres/`.
- Contenido público: sin datos personales ni información institucional
  sensible.
- Español neutro latinoamericano, tú, sin voseo, sin em dash. Commits y
  comentarios en español.

## Últimos cambios realizados

1. **2026-07-25** — Lote 1 del glosario: seis términos nuevos (CRS,
   GeoJSON, GeoParquet, Leaflet, Prueba de humo, Degradación de
   contexto), categoría nueva "Geoespacial", log de lotes inaugurado en
   `cola_pendientes.md`. Se creó este `CLAUDE.md`, que faltaba.
2. **2026-07-09** — Organización del proyecto con disciplina mínima
   BIBLIOTECA (commit `4d76315`).
3. **2026-07-09** — Actualización retroactiva del contexto de uso real
   de los términos (commit `971c2c9`).
4. **2026-07-09** — Primera versión del glosario como proyecto
   independiente (commit `1b3ef0f`).
