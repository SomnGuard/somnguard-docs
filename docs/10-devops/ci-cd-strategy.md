<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Estrategia de CI/CD

**Estado:** En progreso
**Fecha:** 2026-08-19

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

- Definir infraestructura de despliegue (local/nube) — ver preguntas abiertas.
- Definir estrategia de contenedores (Docker) si aplica.
- Mover secretos a un Secret Manager cuando exista la capa de despliegue (hoy se manejan con `.env.*` fuera de git, ver [environments.md](./environments.md)).

## Ver también

- [Ambientes](./environments.md) — ramas, BD y reglas por ambiente
- [Setup local](./local-setup.md) — entorno de desarrollo en local
- [Plan de despliegue](./_template-deployment-plan.md) — plantilla de despliegue por release
- [Release checklist](./_template-release-checklist.md) — gates de salida de un release
- [Plan de rollback](./_template-rollback-plan.md) — contingencia ante fallos