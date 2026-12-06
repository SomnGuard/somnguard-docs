<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Reconciliación documental S11

**Estado:** En progreso
**Fecha:** 2026-12-06 (actualización de evidencia posterior al corte)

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
| Almacenamiento de evidencias (S3 / QA-10-01) | El 5/12 se comprobó carga/lectura/listado y persistencia de S3Mock tras reiniciar el contenedor. El 6/12 una API local aceptó un evento sintético, persistió 1 evento y 1 evidencia en PostgreSQL, subió un JPEG de 658 bytes y recuperó el objeto desde S3Mock con el mismo SHA-256. | La segunda prueba valida API→DB→S3Mock con un dispositivo sintético activado directamente en la base desechable; no cubre interfaz, autorización, SeaweedFS desplegado ni flujo normal de registro del dispositivo. Siguen pendientes capturas autenticadas, prueba de carga/lectura desde UI, arranque completo con todos los clientes y restauración. El [smoke test](./S3Mock-smoke-2026-12-05.md) y la [integración API/DB/S3Mock](./S3-api-db-s3mock-integration-2026-12-06.md) conservan alcance y hashes. |
| App móvil | El README y el código público describen React Native + Expo Router; la rama principal contiene pruebas del hook de login para campos vacíos, envío válido, error de autenticación y corrección del formulario. La medición más reciente disponible (5/12) para la rama S5 registra 81,84 % de líneas, 79,06 % de sentencias, 71,19 % de ramas y 71,89 % de funciones (216 pruebas, 26 suites), en [PR #36](https://github.com/SomnGuard/somnguard-app/pull/36). No demuestra integración en `develop`. | Vincular HU-APP con pantallas, servicios y casos automatizados y volver a verificar cobertura después de integrar los cambios mediante el flujo de ramas. No inferir cobertura global desde el resultado de una sola rama. |
| Artículo (`docs/16-scientific-publications/`) | La página 10 del PDF APA7 dice que no se informan porcentajes porque no hay medición homogénea del sistema; eso sigue siendo cierto para una cifra global, pero existen métricas por API, device y portal. La búsqueda de 4/12 en los ocho repositorios no encontró la fuente `.tex`/`.bib` correcta; un repositorio externo homónimo contiene otro artículo. Los PDFs no incluyen una declaración visible de IA. | Pedir a los autores la ubicación de la fuente correcta; luego validar fechas, commits, alcance de las métricas y citas conforme al registro S8. Insertar una declaración de IA aprobada por autores y regenerar/revisar el PDF. No editar los PDF directamente ni reutilizar el repositorio externo. |

## Resultado

El cotejo comparativo y la lista de diferencias S11 quedan documentados. La actualización de la estrategia de pruebas en esta rama añade el corte 28–29/11 con alcance y limitaciones. El smoke test de S3Mock del 5/12 aporta evidencia de operación S3 local, sin sustituir la validación de integración ni de producción. La sincronización completa de documentos con un release sigue pendiente: no se fija aquí un commit final porque los PR de cobertura no estaban fusionados en el corte registrado y varios documentos requieren revisión sustantiva.

### Actualización de línea base (2026-12-04)

La búsqueda en los repositorios de la organización identificó `final-delivery-2026` en API, DB, Device, Portal, App y Docs; los SHA se registran en [el manifiesto de la línea base](../10-devops/final-delivery-2026-baseline.md). Esta referencia resuelve qué commits comparar, pero no demuestra integración, ejecución conjunta, aprobación de PR ni despliegue. El estado comprobado de Actions y sus límites se resume en [CI/CD](../10-devops/ci-cd-strategy.md). La fuente editable del artículo y las capturas actuales de QA siguen pendientes.

### Verificación API/DB/S3Mock posterior al corte (2026-12-06)

En una instalación local aislada con base PostgreSQL nueva, API y S3Mock, el estado Actuator fue UP; se aplicaron 95 cambios Liquibase y pasaron 38 contratos de esquema seleccionados. Una solicitud sintética a la API produjo un evento y una evidencia persistidos; la imagen de prueba se recuperó desde S3Mock y su SHA-256 coincidió. El resumen verificable está en [S3-api-db-s3mock-integration-2026-12-06.md](./S3-api-db-s3mock-integration-2026-12-06.md). Esta prueba ocurrió después de la congelación del 4/12. No demuestra una sesión de usuario, el recorrido de la interfaz, carga desde el portal, S3 productivo ni la instalación completa.

## Declaración de uso de IA

OpenAI Codex asistió en la comparación documental de S11 el 1 de diciembre de 2026, en la verificación local API/DB/S3Mock del 6 de diciembre y en la redacción de esta matriz. Se utilizaron documentos versionados, código accesible y evidencia de pruebas locales con datos sintéticos. Esta declaración se limita a estas revisiones; no atribuye autoría ni uso histórico de IA a otras personas.
