<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Estrategia de pruebas

**Estado:** En progreso
**Fecha:** 2026-08-19

</div>

</div>

Estrategia de pruebas inicial del proyecto SomnGuard, alineada con la metodología adoptada (Scrum) y la arquitectura definida. Complementa la sección de calidad de `../00-documentation-governance/adopted-methodology.md`.

## Objetivo

Garantizar la calidad del sistema desde el inicio, con un enfoque incremental: comenzar con pruebas unitarias en módulos críticos y madurar hacia pruebas de integración, API y E2E conforme avance el desarrollo.

## Niveles de prueba

| Nivel | Alcance | Herramienta propuesta | Prioridad |
|-------|---------|----------------------|-----------|
| Unitarias | Lógica de dominio y casos de uso del backend | JUnit 5 + Mockito (Maven) | Alta |
| Integración | Persistencia con PostgreSQL, repositorios y migraciones Liquibase (changelogs de `somnguard-db`) | Spring Boot Test + Testcontainers | Alta |
| API | Contratos REST de la API | Spring MockMvc / TestRestTemplate | Media |
| Frontend web | Componentes React JS | Jest + React Testing Library | Media |
| Móvil | Componentes React Native | Jest (React Native Testing Library) | Media |
| E2E | Flujos críticos completos | Playwright (web) | Baja (sprints posteriores) |
| Manual | Aceptación de historias de usuario | Checklist + entorno `qa` | Alta |

## Identificación de casos de prueba

Los casos de prueba se identifican con el prefijo **`TC-`** (convención en [agile-conventions.md](../00-documentation-governance/agile-conventions.md)) y se registran:

- En la evidencia por historia: [_template-test-evidence.md](./_template-test-evidence.md) (formato `test-evidence-HU-<REPO>-NNN.md`).
- En el reporte por sprint/release: [_template-qa-report.md](./_template-qa-report.md).
- En la [matriz de trazabilidad](../04-requirements/traceability-matrix.md), vinculando HU → AC → TC.

Cada caso de prueba declara: precondición, pasos, resultado esperado y trazabilidad al criterio de aceptación (AC) que verifica.

## Criterios de cobertura

- Los módulos críticos (análisis visual en edge, ingesta de eventos, alertas) tendrán prioridad de cobertura.
- Objetivo inicial: al menos un test por caso de uso crítico.
- Para el corte del plan de mejoramiento, el umbral de referencia es al menos 70 % de cobertura de líneas por cada repositorio de código al que aplique el criterio S5. El alcance de cada repositorio debe conservarse explícito; no se debe sumar como si fuera una sola cobertura global.

## Estrategia por módulo

- **security**: pruebas de autenticación, roles y permisos; uso de datos ficticios (nunca datos reales).
- **device-management**: asignación/desasignación, historial y configuración JSONB.
- **telemetry-service**: ingesta de eventos, deduplicación por sincronización offline e integridad de evidencia.
- **monitoring**: generación de notificaciones y transición de estados (emitida, leída).
- **parameterization**: validación de catálogos y reglas de referencia (FK).

## Datos de prueba

- Usar siempre datos ficticios (normativa del proyecto).
- Entornos: `local`, `develop`, `qa`, `main`.
- El entorno `qa` es el punto de validación antes de `main`.

## Criterios de aceptación (DoD)

Una historia se considera probada cuando (aplica a la HU):

- [ ] Pruebas unitarias de los casos de uso implementados pasan.
- [ ] Pruebas de integración con base de datos pasan en entorno `develop`.
- [ ] Flujo principal verificado manualmente en entorno `qa`.
- [ ] No se introdujeron regresiones en módulos relacionados.

## Relación con CI/CD

Las pruebas se ejecutan en GitHub Actions (ver `../10-devops/ci-cd-strategy.md`): unitarias e integración en cada push, E2E en release. El pipeline debe bloquear el merge si las pruebas fallan.

## Requisitos no funcionales

La estrategia verifica los requisitos no funcionales del catálogo (ver [`../04-requirements/non-functional.md`](../04-requirements/non-functional.md)): rendimiento (NFR-04) y escalabilidad (NFR-05) se cubren con pruebas de carga en QA; disponibilidad (NFR-08) se monitorea vía SLOs en observabilidad.

## Pendientes

- Confirmar si `somnguard-db` debe tener una métrica unitaria de líneas o si sus migraciones se verifican con pruebas de aplicación/rollback.
- Definir herramienta de reportes de cobertura y calidad (ej: JaCoCo).
- Incorporar pruebas automatizadas al DoD formal (según metodología).

## Corte de cobertura registrado (28–29 de noviembre de 2026)

Estos resultados pertenecen a los PR preparados para `develop`; son una instantánea histórica de los componentes medidos, no una afirmación de cobertura del sistema completo ni de CI en `main`.

| Repositorio | Cobertura de líneas | Pruebas aprobadas | Evidencia CI |
|---|---:|---:|---|
| API | 70,06 % (3.671/5.240) | 197 | [CI y PR #69](https://github.com/SomnGuard/somnguard-api/actions/runs/46330063964/job/141557584663) |
| Device | 70,27 % (3.240/4.611) | 273 | [CI y PR #32](https://github.com/SomnGuard/somnguard-device/actions/runs/46332974579/job/141566809451) |
| Portal | 72,01 % (2.661/3.695) | 139 | [CI y PR #18](https://github.com/SomnGuard/somnguard-portal/actions/runs/46332561968/job/141565499591) |
| DB | Sin porcentaje de cobertura de código comparable | Apply/rollback/reapply de Liquibase y 38 comprobaciones de contrato de esquema; no equivalen a cobertura de líneas. | Confirmar con el instructor si el umbral de líneas aplica a este repositorio. |
| App móvil | 81,84 % líneas; 79,06 % sentencias; 71,19 % ramas; 71,89 % funciones | 216 pruebas / 26 suites | [PR #36](https://github.com/SomnGuard/somnguard-app/pull/36), CI verde en la rama medida. El resultado no demuestra integración en `develop`. |

El Acta y el plan exigen que el umbral y los CI se evalúen según el flujo de integración aprobado. En el flujo acordado para estos PR, la base es `develop`; el estado de `main` debe comprobarse cuando los cambios se promuevan por el proceso de ambientes.

La fila de App corresponde a la medición más reciente disponible al 5/12/2026 y reemplaza la nota de “no medido” del corte anterior. Los reportes de cobertura son por repositorio y por rama; no se suman en una cifra global. La medición de DB permanece pendiente: las pruebas de migración y los contratos de esquema verifican comportamiento de la base, pero no producen por sí solos cobertura de líneas.

### Declaración de uso de IA para esta actualización

OpenAI Codex asistió en la redacción de esta sección y cotejó los valores con la evidencia archivada de S5 del 28–29/11. El resto de la estrategia no queda atribuido a IA por esta nota.
