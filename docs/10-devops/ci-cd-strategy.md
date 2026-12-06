<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Estrategia de CI/CD

**Estado:** En progreso
**Fecha:** 2026-12-04

</div>

</div>

Estrategia de integración y despliegue continuo del proyecto, alineada con la metodología adoptada (`../00-documentation-governance/adopted-methodology.md`) y el documento de arquitectura.

## Herramienta

- **GitHub Actions** como orquesta de CI/CD.
- **Maven** para build y ejecución de pruebas del backend (Java 21 / Spring Boot 4.1.1).
- Gestión de secretos mediante GitHub Secrets (nunca credenciales en el repositorio).

## Flujo de integración y promoción

Todas las ramas de trabajo parten de `develop` y sus Pull Requests apuntan a `develop`. No se abren PR hacia `qa`, `staging` ni `main`. Tras la revisión, los checks y el merge a `develop`, los ambientes se recorren en este orden: `develop → qa → main`. La validación de QA y la aprobación de producción son gates del proceso de promoción posterior al merge.

El mecanismo de promoción (despliegue del mismo artefacto, tags o actualización de referencias) debe corresponder a la configuración real del repositorio. Esta estrategia no presupone cherry-pick ni una rama distinta por ambiente; donde no exista automatización comprobada, el release debe registrar el commit y las verificaciones realizadas en cada ambiente.

## Pipeline propuesto

La siguiente lista es el pipeline objetivo; no afirma que todos los jobs estén configurados en este repositorio documental.

### Job 1: Build y tests

- Ejecutar en pushes a ramas de trabajo y en PRs dirigidos a `develop`.
- Checkout, setup de Java 21 (Temurin), `mvn verify` y publicación de reportes.

### Job 2: Calidad

- Ejecutar en la validación del PR a `develop`.
- Linters y análisis estático (Spotless/Checkstyle; SonarQube o equivalente propuesto).
- Reporte de cobertura (JaCoCo) y verificación de dependencias contra vulnerabilidades conocidas (OWASP Dependency-Check propuesto).

### Job 3: Promoción a QA

- Disparar después de aprobar una promoción de una versión integrada en `develop`.
- Desplegar al ambiente `qa` y ejecutar pruebas E2E cuando estén disponibles.
- Registrar el commit/artefacto evaluado y el resultado.

### Job 4: Release a producción

- Requerir validación satisfactoria en QA y aprobación explícita del responsable del release.
- Promover el artefacto/revisión aprobada a `main` mediante el mecanismo configurado; no abrir un PR a `main`.
- Empaquetar artefactos, publicar el release y desplegar de forma controlada.

## Implementación verificada en los repositorios

Se revisaron los workflows versionados en la línea base [`final-delivery-2026`](./final-delivery-2026-baseline.md). Esta tabla describe lo que ejecuta el código; no transforma los jobs propuestos arriba en despliegues ya probados.

| Repositorio | CI configurado | Publicación o despliegue configurado |
|---|---|---|
| API | `.github/workflows/ci.yml`: build/test Maven, Checkstyle, validación Compose y build Docker en `main` y `develop`; CI también se dispara en PR a esas ramas. | `docker-publish.yml` publica una imagen GHCR etiquetada con el SHA en pushes a `main` y `develop`. `deploy-production.yml` se dispara tras un `Docker Publish` exitoso de `main`: conecta al VPS por SSH, comprueba la DB compartida, publica y valida un backup, aplica Liquibase, despliega la imagen por SHA y verifica salud Docker y `/actuator/health`; si la salud falla, intenta volver a la imagen API anterior. |
| DB | `liquibase.yml`: valida migraciones y rollback en pushes a `main`, `qa` y `develop`, y en PRs. | `deploy-production.yml` se dispara tras una validación exitosa de `main`; actualiza `somnguard-db` a `origin/main` en el VPS y ejecuta `liquibase update` con contextos `01_ddl,02_dml,03_dcl,04_tcl`. |
| Device | `ci.yml`: Ruff, validación sintáctica de scripts y pytest en pushes y PRs a `main`/`develop`. | No hay workflow de publicación o despliegue en la línea base consultada. La instalación descrita por el README es mediante scripts del repositorio.
| Portal | `ci.yml`: instalación, build de imagen, lint y pruebas en pushes y PRs a `main`/`develop`. | No hay workflow de despliegue en la línea base; `docs/deployment.md` documenta una verificación local de la imagen. |
| App móvil | `ci.yml`: lint y pruebas en pushes y PRs a `main`/`develop`. | No hay workflow de build/publicación móvil en la línea base; el README describe comandos locales/EAS. |
| Documentación | `.github/workflows/` solo contiene `.gitkeep`. | No hay workflow de CI ni despliegue documental configurado. |

El repositorio adicional `somnguard.github.io` es una demostración estática con registros y controles simulados, según su README; no es el portal conectado a la API. El repositorio organizacional `.github` contiene el perfil de la organización, no una aplicación.

### Límites y diferencias con la política de integración

- La regla de contribución documentada para este trabajo se mantiene: las ramas de cambio parten de `develop` y los PR de trabajo apuntan a `develop`; no se abren PR a `qa`, `staging` o `main`.
- Los filtros de CI de API, Device, Portal y App también escuchan PRs a `main`; DB no restringe el evento `pull_request` a una rama. Esos filtros describen la configuración existente, no autorizan a abrir PRs contra esas ramas. Deben alinearse en los repositorios de código si se quiere que GitHub haga cumplir la regla documental.
- No se encontró un workflow que promueva automáticamente `develop → qa → main`, ni un despliegue automático de QA para Portal, App o Device. Los workflows de API y DB reaccionan a cambios/validaciones en `main`; por sí solos no promueven ramas ni prueban todo el sistema integrado.
- En los workflows productivos de `main` hay una discrepancia que se debe resolver antes de considerar reproducible el despliegue conjunto: DB ejecuta Liquibase en la red Docker `somnguard-network`, mientras que el workflow de API exige que PostgreSQL esté conectado a `somnguard-backend`. Esto es una diferencia en YAML versionado; no confirma por sí sola que el VPS esté caído o mal configurado. La configuración local actual de `develop` ya usa la red compartida `somnguard-backend` (API PR #65 y DB PR #40).
- La secuencia de promoción y sus aprobaciones siguen siendo responsabilidad del proceso aprobado por el equipo. Las variables y credenciales de GitHub/VPS no son visibles en estos archivos; no se infiere su valor ni que los ambientes estén configurados correctamente.

Enlaces a los workflows fijados por commit: [API CI](https://github.com/SomnGuard/somnguard-api/blob/a80b4a9b7c972c38f837378334e721e70147530f/.github/workflows/ci.yml), [API publicación](https://github.com/SomnGuard/somnguard-api/blob/a80b4a9b7c972c38f837378334e721e70147530f/.github/workflows/docker-publish.yml), [API producción](https://github.com/SomnGuard/somnguard-api/blob/a80b4a9b7c972c38f837378334e721e70147530f/.github/workflows/deploy-production.yml), [DB validación](https://github.com/SomnGuard/somnguard-db/blob/e1af032352d114181392583a458a672585a5b127/.github/workflows/liquibase.yml), [DB producción](https://github.com/SomnGuard/somnguard-db/blob/e1af032352d114181392583a458a672585a5b127/.github/workflows/deploy-production.yml), [Device CI](https://github.com/SomnGuard/somnguard-device/blob/176976c9ebf7c56c9f627d49612647928207d6b8/.github/workflows/ci.yml), [Portal CI](https://github.com/SomnGuard/somnguard-portal/blob/2d28138df09eb980902533a2ce90c1c319adc661/.github/workflows/ci.yml) y [App CI](https://github.com/SomnGuard/somnguard-app/blob/9057988d8d769e3a69c9f0319dbba14112c82611/.github/workflows/ci.yml). La corrección de red de desarrollo se integró después en [API PR #65](https://github.com/SomnGuard/somnguard-api/pull/65) y [DB PR #40](https://github.com/SomnGuard/somnguard-db/pull/40); no cambia los YAML productivos de la línea base.

## Reglas de protección

| Rama/ambiente | Gate |
|---------------|------|
| `develop` | PR con revisión y checks requeridos en verde; sin push directo de trabajo. |
| `qa` | Validación de QA durante la promoción desde `develop`; no recibe PRs. |
| `staging` | Validación si este ambiente está configurado; no recibe PRs. |
| `main` | Aprobación de release y promoción posterior a QA; no recibe PRs ni push directo de trabajo. |

## Releases

- Versionado semántico: `v{MAJOR}.{MINOR}.{PATCH}` (ej: `v1.0.0`).
- Nombres de artefactos: `somnguard-v{MAJOR}.{MINOR}.{PATCH}.zip`.
- Changelog generado desde los mensajes de commit.

## Pendientes

- Acordar y documentar el mecanismo aprobado de promoción entre ambientes; los workflows consultados no implementan la promoción completa.
- Añadir o documentar validación/despliegue de QA para Portal, App y Device, y resolver la diferencia entre los filtros de PR existentes y la política documentada.
- Aclarar si Liquibase se ejecuta por el workflow de DB y también durante el despliegue del API; mantener un solo procedimiento operativo inequívoco.
- Confirmar por configuración de GitHub/VPS cuáles variables, secretos, protecciones y aprobaciones están realmente habilitados; sus valores no se incluyen en documentación.
- Mantener la gestión de secretos fuera de Git y evaluar un Secret Manager cuando el equipo lo defina (ver [environments.md](./environments.md)).

## Ver también

- [Ambientes](./environments.md) — ramas, BD y reglas por ambiente
- [Setup local](./local-setup.md) — entorno de desarrollo en local
- [Plan de despliegue](./_template-deployment-plan.md) — plantilla de despliegue por release
- [Release checklist](./_template-release-checklist.md) — gates de salida de un release
- [Plan de rollback](./_template-rollback-plan.md) — contingencia ante fallos
