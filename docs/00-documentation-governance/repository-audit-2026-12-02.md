<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Auditoría general del repositorio

**Estado:** En progreso
**Fecha:** 2026-12-04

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

- Los workflows de API/DB para producción y los filtros CI de los seis repositorios runtime ya se documentaron en la ampliación del 4/12. Aún deben confirmarse las variables/protecciones privadas y el mecanismo aprobado de promoción; los archivos revisados no automatizan la secuencia completa.
- El manual de usuario conserva marcadores de capturas pendientes; solo se pueden cerrar con capturas actuales de una sesión autorizada y datos de prueba.
- La auditoría APA 7 identifica correcciones candidatas, pero falta la fuente editable correcta (`.tex`/`.bib`) del artículo SomnGuard. El proyecto externo con nombre parecido es otro artículo. Por ello no se alteraron los PDF ni se atribuyó a los autores una declaración histórica de uso de IA.
- Varios documentos heredados, índices y guías auxiliares no siguen el encabezado de estado/fecha de `documentation-rules.md`. Se dejaron intactos cuando agregar metadatos exigía inferir estado, autoría o fecha de revisión.
- El PDF del mapa de procesos fue renderizado para su revisión visual; debe cotejarse con la fuente editable antes de certificar que refleja el flujo vigente.
- La línea base por tags se fijó el 4/12 con seis commits independientes; S11 sigue pendiente de trazabilidad HU→prueba→captura y validación integrada sobre esa referencia.

## Validación realizada

- Escaneo estático de 731 enlaces locales Markdown y 120 rutas `src`/`href` HTML; no se encontraron rutas locales rotas.
- Revisión de índices: todos los documentos Markdown activos de primer nivel (sin contar plantillas) aparecen en el README de su sección.
- Inventario estructural de PDF, DOCX y XLSX, sin modificar archivos binarios.
- Comparación de nombres de diagramas Mermaid con sus exportaciones PNG.
- Búsqueda de marcadores de trabajo; los encontrados corresponden a plantillas, material histórico o pendientes explícitos como las capturas del manual.

## Ampliación multi-repositorio (2026-12-04)

Por indicación del equipo se amplió la revisión a los ocho repositorios públicos visibles de la organización SomnGuard: los seis repositorios de la solución, el sitio `somnguard.github.io` y el repositorio de perfil `.github`. Se inspeccionaron sus ramas `main` y, para resolver la red de desarrollo, las ramas `develop` de API y DB y los PRs de red fusionados. No se recorrió cada rama de trabajo de los ocho repositorios. La lectura fue estática; no se consultaron secretos, reglas administrativas privadas, servidores ni datos de usuarios.

### Información encontrada e incorporada

- Se identificó el tag anotado `final-delivery-2026` en API, DB, Device, Portal, App y Docs. Cada tag apunta al `main` de su propio repositorio al 4/12/2026. Los seis SHA están en [la línea base multi-repositorio](../10-devops/final-delivery-2026-baseline.md); no son un único commit compartido y no prueban que la solución se ejecutara como conjunto.
- Se reemplazó la afirmación de que no había despliegues productivos versionados: API tiene publicación GHCR por SHA y workflow de producción con backup validado, Liquibase, despliegue y comprobación de salud; DB tiene workflow de validación Liquibase y migración en producción. Los filtros, componentes sin despliegue automatizado y las diferencias con la política de ramas están descritos en [CI/CD](../10-devops/ci-cd-strategy.md) y [ambientes](../10-devops/environments.md).
- El sitio `somnguard.github.io` se documentó como demo estática con datos de muestra y autenticación/acciones simuladas. No se usa como evidencia de los flujos reales del portal o la app.
- La búsqueda en los ocho árboles confirma que `docs/02-domain/01-process-map/` contiene el PDF del mapa y un README, pero no una fuente editable del mapa. No se puede certificar que el PDF represente el flujo vigente sin esa fuente o validación del responsable del proceso.
- La búsqueda de fuente de publicación encontró PDFs SomnGuard en Docs, pero ningún `.tex`/`.bib` correspondiente. El repositorio externo `reivyng/articulo-aplicada` que coincide por nombre contiene un artículo distinto; no se usó ni se modificó.
- Se corrigieron el onboarding y manuales operativos que aún llamaban “esqueleto” al backend o usaban el perfil, endpoint y archivos `.env` desactualizados; ahora reflejan los repositorios separados y las referencias del API/DB.
- Se corrigieron los ejemplos de respaldo que escribían en `/backups` dentro del contenedor, aunque el Compose DB no monta esa ruta; ahora la salida se redirige a una carpeta local de host y se advierte que es una plantilla no ejecutada.
- Se contrastaron los Compose de DB y API en `develop` y los PRs fusionados [API #65](https://github.com/SomnGuard/somnguard-api/pull/65) y [DB #40](https://github.com/SomnGuard/somnguard-db/pull/40): DB crea `somnguard-backend` y el alias `somnguard-postgres`, API usa ambos. Se retiró del setup local el enlace manual de red que ya no aplica a esas ramas.
- Se detectó una diferencia separada en producción: el workflow DB de `main` aún ejecuta Liquibase en `somnguard-network`, mientras el workflow API espera PostgreSQL en `somnguard-backend`. Quedó en el backlog para que el equipo confirme la red VPS y alinee los workflows; no se intentó cambiar configuración productiva.

### Pendientes que no pueden completarse solo con repositorios

- Capturas actuales de los flujos del portal y la app: requieren una sesión QA autorizada, datos sintéticos y confirmación para conservar/publicar las imágenes. La demo estática no las sustituye.
- Fuente editable correcta del artículo SomnGuard y validación de citas/declaración de IA por sus autores. Los PDFs no se alteraron.
- Fuente editable o aprobación del responsable del mapa de procesos.
- Comprobar la configuración privada de GitHub/VPS, protecciones, secretos, despliegue real y ambientes QA. Los workflows muestran código configurado, no prueban que esos servicios estén activos.
- Confirmar y alinear con los responsables la red que usa PostgreSQL en producción: el workflow DB y el de API declaran nombres distintos. No se inspeccionó ni se tocó el VPS.
- Alinear en los repositorios de runtime los filtros de PR a `main` o sin filtro si el equipo quiere que Actions imponga la política de PR solo a `develop`. La política documentada no se cambió y no se abrió ningún PR contra otras ramas.

La referencia coordinada resuelve la identificación de versiones, pero no la sincronización funcional completa descrita por S11: siguen pendientes la trazabilidad HU→prueba→captura, el cotejo de arquitectura y la validación integrada sobre esa línea base.

## Declaración de uso de IA

OpenAI Codex asistió en el inventario, análisis de consistencia y redacción de la auditoría inicial el 2 de diciembre de 2026, y en la ampliación multi-repositorio y las correcciones del 4 de diciembre de 2026. La declaración se limita a estas revisiones; no atribuye uso de IA ni autoría en documentos preexistentes.
