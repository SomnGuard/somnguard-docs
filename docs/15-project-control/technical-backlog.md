<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Backlog técnico

**Estado:** En progreso
**Fecha:** 2026-12-04

</div>

</div>

Deuda técnica abierta del proyecto SomnGuard, contrastada el 4 de diciembre de 2026 con el tag `final-delivery-2026` de los seis repositorios de la solución. El API ya incluye módulos y casos de uso; el backlog no debe describirlo como un esqueleto. Esta revisión corrige los ítems verificablemente desactualizados, pero no declara completa la cobertura funcional ni sustituye la revisión de cada historia.

## Leyenda

- **Impacto**: Bajo / Medio / Alto — efecto sobre despliegue, integridad o velocidad del equipo.
- **Prioridad**: P0 (bloqueante) · P1 (alta) · P2 (media) · P3 (baja).
- **Estado**: Abierto · En curso · Resuelto · Reformulado (la descripción original dejó de representar la brecha real).

## Deuda técnica activa

| ID | Descripción | Impacto | Prioridad | Módulo(s) afectado(s) | Estado |
|----|-------------|---------|-----------|----------------------|--------|
| TD-001 | **Verificar exposición histórica de secretos**: los árboles de los tags consultados contienen `.env.example`, no un `.env` con valores reales. Esta inspección no determina si hubo secretos en commits anteriores ni si una credencial externa sigue activa. El responsable debe ejecutar el escaneo histórico aprobado y rotar cualquier secreto expuesto. | Alto | P0 | Todos | Abierto |
| TD-002 | **Inventario de implementación por HU**: la descripción “capa de aplicación no construida” quedó obsoleta; el API contiene módulos y casos de uso. No se verificó que todos los criterios de aceptación estén cerrados. Sustituir la deuda genérica por gaps ligados a HU, pruebas y commits concretos. | Alto | P1 | Todos los módulos | Reformulado (2026-12-04) |
| TD-003 | **Contrato OpenAPI estático incompleto**: API incluye SpringDoc y publica `/v3/api-docs` en ejecución; Docs versiona `contracts/openapi/streaming.yaml`, pero no se encontraron los seis YAML que menciona este ítem. Decidir si se exporta y versiona el contrato completo por release; no afirmar que la API carece de contrato ejecutable. | Medio | P2 | API / Docs | Abierto |
| TD-004 | **Documentación por módulo**: `09-modules/modules/_template/` lista; `modules/security/` documentado desde 2026-09-01 (README, data-model, events, decisions, features-analysis; runbook pendiente). | Medio | P2 | 09-modules | Resuelto (instancia security 2026-09-01; runbook → TD-008) |
| TD-005 | **Catálogos sin semillas definidas**: valores iniciales de `parameterization` fijados en `data-dictionary.md` y seeds `001..008` (categorías, severidades, sonidos, tipos, estados). | Medio | P2 | parameterization | Resuelto (verificado 2026-09-05) |
| TD-006 | **Estados de negocio sin decisión**: si usar catálogo parametrizable genérico o `VARCHAR + CHECK` para estados de dispositivo/evento (ver [modeling-conventions](../06-data-architecture/modeling-conventions.md) y QR-013 en [open-questions](./open-questions.md)). | Medio | P2 | telemetry-service, device-management | Resuelto (ADR-009 aceptada 2026-08-22: `status_category` + `status`) |
| TD-007 | **Driver JDBC / dependencias de build sin fijar**: el `pom.xml` existe en la raíz de API, declara Java 21, Spring Boot 4.1.1 y el driver PostgreSQL runtime (versión gestionada por el parent Maven). | Medio | P1 | somnguard-api | Resuelto en `final-delivery-2026` (2026-12-04) |
| TD-008 | **Runbook de security pendiente**: `modules/security/` documentado salvo `runbook.md` exigido por la plantilla. | Bajo | P3 | 09-modules | Abierto |
| TD-009 | **Implementar provisioning/self-register/claim**: el API del tag incluye `POST /api/v1/devices/provisioning-tokens`, `/self-register` y `/claim`; DB incluye las migraciones de token, auditoría y claim, además de rollbacks. La nota abierta original no se contrastó con el código reciente. | Alto | P1 | device_management, security, DB | Resuelto en `final-delivery-2026` (2026-12-04); probar flujo integrado por HU antes de cerrar cobertura |
| TD-010 | **Implementar ADR-011 (solo global)**: DDL (`global_config`, `global_config_history`, `device.applied_config_version` + regularizar `pending_config_update`), bump en `ParameterizationController` (misma tx + history), `GET /config` versionado (persiste `device_config/history`), `heartbeat` manual-only, `GET /config/status`, `PATCH 410`, `POST /refresh`, backfill `applied=0`, UI app `applied vs available`, caché + fusión `detection_thresholds` en device. Código implementado 2026-09-15 (enmienda manual-only); Q-021 ratificada. | Alto | P1 | parameterization, device_management, device, app/portal, db | Resuelto 2026-09-15 |

## Brechas agregadas tras el cruce multi-repositorio

Estos puntos se contrastaron entre `final-delivery-2026`, las ramas `develop` y los workflows productivos versionados. Describen estado del código/configuración, no una afirmación de que los ambientes remotos estén caídos.

| ID | Descripción | Impacto | Prioridad | Módulo(s) afectado(s) | Estado |
|----|-------------|---------|-----------|----------------------|--------|
| TD-011 | **Red compartida Compose para desarrollo local**: API usa la red externa `somnguard-backend` y resuelve PostgreSQL como `somnguard-postgres`. La incompatibilidad del baseline DB quedó corregida en `develop` por [API PR #65](https://github.com/SomnGuard/somnguard-api/pull/65) y [DB PR #40](https://github.com/SomnGuard/somnguard-db/pull/40); el Compose DB actual crea esa red y alias. El tag DB `final-delivery-2026` sigue siendo anterior al cambio. | Alto | P1 | somnguard-api, somnguard-db | Resuelto en `develop` (2026-12-04); promoción pendiente |
| TD-012 | **Filtros de PR de CI alineados con la política de ramas**: workflows de API/Device/Portal/App también disparan en PR a `main`, y DB no limita el evento de PR por rama; no se encontró promoción automática `develop → qa → main`. Mantener la regla de contribución (PR de trabajo solo a `develop`) y alinear los triggers/proceso con el equipo. | Medio | P2 | CI en repositorios runtime | Abierto |
| TD-013 | **Validación/despliegue automatizado de QA no comprobado**: no se encontró workflow de deploy QA para Portal, App o Device, ni pipeline de release que promueva todos los componentes. Confirmar el procedimiento operativo y documentar/automatizar los gates acordados. | Medio | P2 | somnguard-portal, somnguard-app, somnguard-device | Abierto |
| TD-014 | **Red de PostgreSQL no alineada entre workflows productivos**: el workflow de producción de DB en `main` ejecuta Liquibase en `somnguard-network`; el workflow productivo de API espera que PostgreSQL esté conectado a `somnguard-backend`. Confirmar la topología real del VPS y alinear workflow/Compose, alias y nombres de red antes de afirmar que la ruta productiva DB→API es reproducible. La lectura del YAML no comprueba el estado del VPS. | Alto | P1 | somnguard-api, somnguard-db | Abierto |

## Criterio de ingreso al backlog

Un ítem entra aquí cuando: (1) está identificado con módulo y evidencia concreta, (2) tiene impacto y prioridad asignados, y (3) no es una tarea de contenido puramente documental (esas van a las ramas `docs/*`). Al resolverse se marca como Resuelto y se mueve al histórico en el cierre de iteración.

## Ver también

- [Product backlog](../03-product-definition/product-backlog.md)
- [Riesgos](./risks.md)
- [Dependencias](./dependencies.md)


