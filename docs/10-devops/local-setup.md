<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Setup local

**Estado:** En progreso
**Fecha:** 2026-12-04

</div>

</div>

Cómo levantar en local la base de datos, migraciones, almacenamiento de evidencia y API. Para el enlace de red se debe usar el estado actual de las ramas `develop` de API y DB: la corrección se integró en [API PR #65](https://github.com/SomnGuard/somnguard-api/pull/65) y [DB PR #40](https://github.com/SomnGuard/somnguard-db/pull/40). La etiqueta [`final-delivery-2026`](./final-delivery-2026-baseline.md) es una referencia histórica anterior a esa corrección en DB; no mezcle el Compose de ese tag con el de `develop`. Este procedimiento no es una ejecución de QA ni una guía de despliegue remoto.

## Prerrequisitos

- Docker + Docker Compose.
- Java 21 (Temurin) + Maven.
- Repositorios `somnguard-db` y `somnguard-api` clonados en carpetas separadas.
- Docker Compose v2.

Para reproducir la configuración local documentada aquí, actualice ambos clones a la rama `develop` antes de empezar. La red compartida se corrigió después del tag `final-delivery-2026` en DB. En cada repositorio, si no hay cambios locales pendientes, use `git fetch origin` y `git switch develop`; luego actualice con `git pull --ff-only origin develop`.

## Arquitectura local

- **Una única base de datos PostgreSQL 16** en contenedor (BD `somnguard`, un schema por módulo).
- **Liquibase** y PostgreSQL se ejecutan desde el Compose de `somnguard-db`; el API tiene su propio Compose en `somnguard-api`.
- **Evidencia multimedia** usa el contrato S3. Para desarrollo local, `somnguard-api/docker-compose.yml` proporciona Adobe S3Mock; no es un servidor MinIO aunque el servicio de Compose conserva el alias `minio`.
- Ambos Compose leen su propio `.env`, creado desde `.env.example`. El perfil de desarrollo del API es `dev` (`SPRING_PROFILES_ACTIVE=dev`), no `develop`.

> **Nota de secretos:** los archivos `.env.*` no deben contener contraseñas reales versionadas. Usar `.env.example` como plantilla y mantener los valores reales fuera de git (ver [política de seguridad](../00-documentation-governance/security-policy.md)).

## Pasos

1. **Preparar la configuración y levantar Postgres (repositorio `somnguard-db`):**

   ```powershell
   Copy-Item .env.example .env
   # Edita .env y define credenciales locales; nunca uses valores productivos.
   docker compose --env-file .env up -d postgres
   ```

2. **Aplicar las migraciones (repositorio `somnguard-db`):**

   ```powershell
   docker compose --env-file .env --profile tooling run --rm --build liquibase update
   ```

3. **Preparar API, S3Mock y correo local (repositorio `somnguard-api`, rama `develop`):**

   ```powershell
   Copy-Item .env.example .env
   # Alinea POSTGRES_DB, POSTGRES_USER, POSTGRES_PASSWORD y DATABASE_NETWORK
   # con somnguard-db; conserva valores solo locales.
   docker compose --env-file .env up -d --build api
   ```

   El Compose de DB en `develop` crea la red nombrada `somnguard-backend` y registra el alias DNS `somnguard-postgres`; API se conecta a esa red externa. No se requiere ejecutar `docker network connect`. El servicio `api` inicia sus dependencias declaradas `minio` (Adobe S3Mock) y `mailhog`. S3Mock publica `http://localhost:9000` y en la red de Compose responde en `http://minio:9090`; el API obtiene esta última URL de `.env`.

4. **Verificar salud:**

   ```powershell
   docker compose --env-file .env ps
   Invoke-RestMethod http://localhost:8080/actuator/health
   ```

   La ruta Actuator y el perfil `dev` se basan en la configuración/README del API. El detalle de health puede variar según configuración.

## Rollback local (repositorio `somnguard-db`)

```bash
docker compose --env-file .env --profile tooling run --rm liquibase rollbackCount 1
```

Para volver a un release etiquetado: `rollback <tag>` (los tags se definen en `04_tcl/`; ver [convenciones de modelado](../06-data-architecture/modeling-conventions.md)).

## Apagar y limpiar

```bash
docker compose --env-file .env down        # desde cada repositorio, detiene ese stack
docker compose --env-file .env down -v     # también borra los volúmenes de ese proyecto
```

Para detener el almacenamiento local sin eliminar sus objetos, desde `somnguard-api` ejecute `docker compose --env-file .env stop minio`. El volumen `s3mock-data` conserva los objetos al reiniciar; no use `docker compose down -v` si necesita conservarlos.

## Orden recomendado

Aplicar primero `parameterization` (catálogos) y `security` (identidad), y luego el resto de módulos que los referencian.

## Ver también

- [Ambientes](./environments.md)
- [Estrategia de CI/CD](./ci-cd-strategy.md)
- [ADR-006: almacenamiento compatible con S3](../05-architecture/decisions/records/ADR-006-minio-evidence-storage.md)
- [Política de seguridad](../00-documentation-governance/security-policy.md)
