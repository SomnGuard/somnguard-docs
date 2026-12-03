<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Auditoría general del repositorio

**Estado:** En progreso
**Fecha:** 2026-12-02

</div>

</div>

## Alcance

Se revisó la estructura activa de `SomnGuard/somnguard-docs`, sus índices, enlaces Markdown, guía de contribución, flujo de ramas, referencias entre documentos y entregables PDF/DOCX/XLSX. Al inicio de la revisión, el árbol contenía 274 archivos: 159 Markdown, 34 fuentes Mermaid, 20 PDF, 6 DOCX y 2 XLSX, además de imágenes y recursos de soporte. La auditoría añadió este informe; los documentos de `docs/99-archive/` se conservaron como historia y no se reescribieron.

La comprobación fue estática. No se ejecutaron suites de software ni se hicieron despliegues. Los PDF y DOCX se revisaron mediante extracción de texto y estructura; el mapa de procesos, que no contiene texto extraíble, también se renderizó y revisó visualmente. La extracción no certifica la apariencia visual de todas las páginas ni sustituye la aprobación de autores.

## Correcciones aplicadas

- Corregido el enlace relativo a la captura `01-docker-ps.png` en el índice de evidencias de despliegue.
- Actualizada la guía de contribución para incluir la sección `16-scientific-publications`.
- Reconciliadas las instrucciones de PR y promoción: las ramas de trabajo nacen de `develop`, todos los PR apuntan a `develop` y la secuencia de ambientes `develop → qa → main` se trata como promoción posterior. Se eliminó la instrucción de abrir PR a `qa`/`main` en las guías de integración, metodología, seguridad, arquitectura, onboarding, reglas del proyecto y plantillas relacionadas.
- Añadidos al índice de sección los informes QA/S11, los manuales técnico y de usuario, el análisis de features del módulo security y el PDF de despliegue, que estaban presentes en el repositorio, pero no aparecían en sus README. La plantilla de PR ahora indica explícitamente el destino `develop`.
- Añadidos los encabezados de metadatos requeridos a los informes S8 y S11, y enlazada esta auditoría desde los índices raíz y de gobernanza.
- Verificadas las correspondencias de los diagramas de `docs/08-uml`: las 22 fuentes Mermaid tienen exportación PNG con el mismo nombre; no se hallaron faltantes ni exportaciones huérfanas.

## Pendientes que requieren fuente o validación externa

- El mecanismo técnico que actualiza las referencias/artefactos de `qa` y `main` no queda determinado por el contenido de este repositorio. Confirmar la configuración real de cada repositorio antes de convertir la propuesta de CI/CD en un procedimiento ejecutable.
- El manual de usuario conserva marcadores de capturas pendientes; solo se pueden cerrar con capturas actuales de una sesión autorizada y datos de prueba.
- La auditoría APA 7 identifica correcciones candidatas, pero falta el proyecto editable `articulo-aplicada` (`.tex`/`.bib`). Por ello no se alteraron los PDF de publicación ni se atribuyó a los autores una declaración histórica de uso de IA.
- Varios documentos heredados, índices y guías auxiliares no siguen el encabezado de estado/fecha de `documentation-rules.md`. Se dejaron intactos cuando agregar metadatos exigía inferir estado, autoría o fecha de revisión.
- El PDF del mapa de procesos fue renderizado para su revisión visual; debe cotejarse con la fuente editable antes de certificar que refleja el flujo vigente.
- La reconciliación S11 sigue indicando que falta fijar un commit de release común y actualizar las capturas/manuales con esa versión identificada.

## Validación realizada

- Escaneo estático de 731 enlaces locales Markdown y 120 rutas `src`/`href` HTML; no se encontraron rutas locales rotas.
- Revisión de índices: todos los documentos Markdown activos de primer nivel (sin contar plantillas) aparecen en el README de su sección.
- Inventario estructural de PDF, DOCX y XLSX, sin modificar archivos binarios.
- Comparación de nombres de diagramas Mermaid con sus exportaciones PNG.
- Búsqueda de marcadores de trabajo; los encontrados corresponden a plantillas, material histórico o pendientes explícitos como las capturas del manual.

## Declaración de uso de IA

OpenAI Codex asistió en el inventario, análisis de consistencia, correcciones descritas y redacción de este informe el 2 de diciembre de 2026. La declaración se limita a esta auditoría y no atribuye uso de IA ni autoría en documentos preexistentes.
