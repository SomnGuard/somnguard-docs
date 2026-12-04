<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Reconciliación documental S11

**Estado:** En progreso
**Fecha:** 2026-12-04

</div>

</div>

# Reconciliación documental S11 — SomnGuard

**Fecha del cotejo:** 1 de diciembre de 2026
**Base de evidencia:** documentos del repositorio `SomnGuard/somnguard-docs` en `develop` (74d2cab), clones locales disponibles del 1/12 y fuente pública de la app móvil en `main` (commit 9057988). Las cifras de cobertura se refieren a los PR registrados el 29/11 y no demuestran integración en `main`.

## Diferencias frente a la versión construida

| Artefacto | Evidencia y diferencia observada | Corrección o comprobación pendiente |
|---|---|---|
| Requisitos y trazabilidad (`docs/04-requirements/`) | La matriz y el informe de diseño conservan estado **En progreso** (fechas de agosto de 2026). Las historias sí contemplan API, device, portal y app; la guía de usuario, el artículo y las evidencias de noviembre no forman todavía una trazabilidad final, identificada por versión/commit, desde requisito hasta prueba y pantalla. El 4/12 se fijó el conjunto de tags `final-delivery-2026` por repositorio, pero no una ejecución integrada. | Usar la línea base coordinada (SHA por repo en `docs/10-devops/final-delivery-2026-baseline.md`) y completar en la matriz cada HU/AC con implementación, test y evidencia actual. No declarar completa la cobertura funcional con base solo en los títulos de las historias. |
| Diseño (`docs/05-architecture/software-design-report.md`) | El informe está marcado **En progreso** y tiene fecha 19/08/2026. Las ramas locales usadas en las evidencias posteriores contienen cambios funcionales, pero el informe no señala un commit de sistema ni compara sus decisiones con esos cambios. | Revisar arquitectura contra los commits de release, marcar decisiones vigentes/retiradas y mantener explícito aquello que no está implementado. |
| Estrategia y pruebas (`docs/11-quality-assurance/test-strategy.md`) | Antes de esta rama, la estrategia no definía el porcentaje objetivo; esta actualización incorpora el umbral del plan y el corte S5 del 29/11 documenta API 70,06 % (197 pruebas), device 70,27 % (273) y portal 72,01 % (139), con PR y CI verdes. No son métricas homogéneas del producto completo. | Incorporar el corte fechado y el umbral del plan, y aclarar que DB se validó con apply/rollback/reapply Liquibase, mientras que app y DB no tienen en esa evidencia una métrica de líneas comparable. Confirmar alcance de DB con el instructor. Volver a verificar los gates sobre los commits que se promuevan a `main`. |
| Manual de usuario (`docs/14-training-and-adoption/manual-usuario-somnguard.md`) | Indica revisión de portal/app el 9/10/2026 y mantiene cinco marcadores “Captura pendiente” para login, monitoreo, historial e inventario. No se puede presentar como evidencia de la interfaz actual. | Reemplazar cada marcador con captura reciente de datos de prueba, sin credenciales ni datos personales; actualizar pasos solo después de verificar el flujo y la versión del cliente. |
| App móvil | El README y el código público describen React Native + Expo Router; la rama principal contiene pruebas del hook de login para campos vacíos, envío válido, error de autenticación y corrección del formulario. El `package.json` tiene `jest --ci`; no se halló en el material revisado un reporte de cobertura de líneas. | Añadir app al inventario de verificación, ejecutar sus pruebas/cobertura cuando corresponda y conectar HU-APP con pantallas, servicios y casos automatizados. No inferir cobertura desde la existencia de pruebas. |
| Artículo (`docs/16-scientific-publications/`) | La página 10 del PDF APA7 dice que no se informan porcentajes porque no hay medición homogénea del sistema; eso sigue siendo cierto para una cifra global, pero existen métricas por API, device y portal. La búsqueda de 4/12 en los ocho repositorios no encontró la fuente `.tex`/`.bib` correcta; un repositorio externo homónimo contiene otro artículo. Los PDFs no incluyen una declaración visible de IA. | Pedir a los autores la ubicación de la fuente correcta; luego validar fechas, commits, alcance de las métricas y citas conforme al registro S8. Insertar una declaración de IA aprobada por autores y regenerar/revisar el PDF. No editar los PDF directamente ni reutilizar el repositorio externo. |

## Resultado

El cotejo comparativo y la lista de diferencias S11 quedan documentados. La actualización de la estrategia de pruebas en esta rama añade el corte 28–29/11 con alcance y limitaciones. La sincronización completa de documentos con un release sigue pendiente: no se fija aquí un commit final porque los PR de cobertura no estaban fusionados en el corte registrado y varios documentos requieren revisión sustantiva.

### Actualización de línea base (2026-12-04)

La búsqueda en los repositorios de la organización identificó `final-delivery-2026` en API, DB, Device, Portal, App y Docs; los SHA se registran en [el manifiesto de la línea base](../10-devops/final-delivery-2026-baseline.md). Esta referencia resuelve qué commits comparar, pero no demuestra integración, ejecución conjunta, aprobación de PR ni despliegue. El estado comprobado de Actions y sus límites se resume en [CI/CD](../10-devops/ci-cd-strategy.md). La fuente editable del artículo y las capturas actuales de QA siguen pendientes.

## Declaración de uso de IA

OpenAI Codex asistió en la comparación documental de S11 el 1 de diciembre de 2026 y en la redacción de esta matriz. Se utilizaron documentos versionados, código accesible y evidencia de pruebas ya archivada. Esta declaración se limita a la revisión descrita; no atribuye autoría ni uso histórico de IA a otras personas.
