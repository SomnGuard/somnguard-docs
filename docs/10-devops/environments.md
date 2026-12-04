<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Ambientes

**Estado:** En progreso
**Fecha:** 2026-12-04

</div>

</div>

Los ambientes del sistema SomnGuard, cómo se configuran y qué reglas rigen en cada uno. Complementa a [git-conventions](../00-documentation-governance/git-conventions.md) y a [local-setup.md](./local-setup.md).

## Los tres ambientes

Los ambientes representan etapas de madurez creciente. El PR de integración siempre apunta a `develop`; `qa`, `staging` (si existe) y `main` no reciben PRs. Los cambios llegan a QA y producción mediante el proceso de promoción posterior a la integración.

| Ambiente | Rama | Propósito | Base de datos | Migraciones |
|----------|------|-----------|---------------|-------------|
| **develop** | `develop` | Integración del trabajo en curso | BD de desarrollo | Forward + rollback local permitido |
| **qa** | `qa` | Validación funcional y técnica (previa al release) | BD de QA | **Forward-only** |
| **main** | `main` | Producción / documentación estable | BD de producción | **Forward-only** |

Promoción: **`develop → qa → main`**. Los PRs se dirigen únicamente a `develop`; la actualización de QA y producción sigue el proceso de release aprobado. El mecanismo técnico debe coincidir con la configuración real y se documenta en [git-conventions.md](../00-documentation-governance/git-conventions.md) y [ci-cd-strategy.md](./ci-cd-strategy.md).

## Estado de implementación comprobado

La línea base consultada es [`final-delivery-2026`](./final-delivery-2026-baseline.md). Los repositorios sí contienen automatización de producción para API y DB; no se encontró automatización de despliegue a QA ni publicación automática para Portal, App o Device.

| Repositorio | `develop` | `qa` | `main` / producción |
|---|---|---|---|
| API | CI y publicación de imagen GHCR por SHA | No se encontró despliegue QA en los workflows | Tras un `Docker Publish` exitoso asociado a `main`, despliega por SSH; valida DB, guarda y valida un backup, aplica Liquibase, despliega API y comprueba salud. |
| DB | Validación de migraciones/rollback | Validación de migraciones/rollback | Tras una validación exitosa asociada a `main`, ejecuta Liquibase en el VPS. |
| Device | CI (Ruff, scripts y pytest) | Sin workflow dedicado | CI; no se encontró despliegue automatizado. |
| Portal | CI (build, imagen, lint y pruebas) | Sin workflow dedicado | CI; no se encontró despliegue automatizado. |
| App móvil | CI (lint y pruebas) | Sin workflow dedicado | CI; no se encontró build/publicación automatizada. |
| Documentación | Sin CI configurado | Sin CI configurado | Sin despliegue configurado en Actions. |

Los archivos de Actions reaccionan a ramas ya actualizadas; no se encontró un workflow que mueva referencias entre `develop`, `qa` y `main`. Se conserva la regla de trabajo documentada: los PR de cambios se dirigen a `develop`; la promoción posterior debe realizarse mediante el proceso aprobado por el equipo. Los filtros de CI existentes en varios repositorios incluyen PR a `main` y DB no restringe PR por rama. Es una diferencia que requiere alineación en esos repositorios si se quiere aplicar la regla mediante automatización.

El detalle de los triggers y sus límites está en [Estrategia de CI/CD](./ci-cd-strategy.md). Esta verificación de archivos no demuestra que los secretos, reglas de protección, máquinas o servicios estén disponibles, ni sustituye una ejecución de despliegue.

## Archivos de entorno y secretos

En los tags consultados, API y DB versionan `.env.example` y sus Compose leen un archivo local llamado `.env`; no se encontraron `.env.develop`, `.env.qa` o `.env.main` como convención implementada. API selecciona perfiles `dev`, `qa`, `prod` o `test` mediante `SPRING_PROFILES_ACTIVE`. Los valores reales deben quedar fuera de Git.

En el workflow de producción del API se leen `.env` bajo `$HOME/somnguard/deploy/api` y `$HOME/somnguard/deploy/db`. Las acciones de API/DB refieren las variables de repositorio `VPS_HOST`, `VPS_USER` y el secreto `VPS_SSH_PRIVATE_KEY`. Se documentan los nombres porque están escritos en los workflows; no se conocen ni se registran sus valores.

### Configuración local — `.env` por repositorio

Cada repositorio mantiene su propio `.env` ignorado por Git. Para desarrollo, se parte de la plantilla versionada y se completan valores locales ficticios/seguros:

```powershell
Copy-Item .env.example .env
```

DB y API deben usar los mismos valores locales de `POSTGRES_DB`, `POSTGRES_USER` y `POSTGRES_PASSWORD`. Para levantar la base:

```powershell
docker compose --env-file .env up -d postgres
```

El paso de Liquibase y la red compartida de desarrollo se detallan en [setup local](./local-setup.md). En `develop`, los Compose actuales comparten `somnguard-backend` y el alias `somnguard-postgres` (API PR #65 y DB PR #40); el tag DB `final-delivery-2026` no incluye todavía esa corrección. Estas plantillas no prueban que los ambientes remotos tengan configuración equivalente; no suba `.env` ni valores reales.

## Base de datos por ambiente

- Cada ambiente tiene su **propia base de datos**, con la misma estructura: **una BD `somnguard`, un schema por módulo** (`security`, `parameterization`, `device_management`, `telemetry_service`, `monitoring`, `analytics`). Ningún módulo escribe en `public`.
- **Datos por ambiente:**
  - `develop` admite **datos de prueba** (seeds con `context`/`labels` de Liquibase).
  - `qa`/`main` reciben **solo catálogos de negocio** (semillas reales, idempotentes con `ON CONFLICT DO NOTHING`).
- En `qa`/`main` las migraciones son **forward-only**; el rollback es plan de contingencia documentado, no operación rutinaria.

## Advertencia de secretos

> **Riesgo real y prioritario.** Los archivos `.env.*` no deben contener contraseñas reales versionadas en git. Si una credencial queda en el repositorio (o en su historial), cualquiera con acceso obtiene acceso a los datos del ambiente, incluida PII sujeta a la Ley 1581/2012.

Reglas:

- Versionar únicamente un **`.env.example`** con valores ficticios como plantilla; mantener los valores reales **fuera de git**.
- Ante una credencial que haya estado versionada: **rotar primero, avisar después** (ver [política de seguridad](../00-documentation-governance/security-policy.md)).
- Estado objetivo: mover los secretos a un **Secret Manager** cuando exista la capa de despliegue.

## Referencias

- [local-setup.md](./local-setup.md) — comandos por ambiente
- [ci-cd-strategy.md](./ci-cd-strategy.md) — validación y promoción por ambiente
- [final-delivery-2026-baseline.md](./final-delivery-2026-baseline.md) — tag coordinado y commits de `main` por repositorio
- [git-conventions.md](../00-documentation-governance/git-conventions.md) — ramas protegidas y flujo de PR hacia `develop`
- [architecture-document.md](../05-architecture/architecture-document.md#13-despliegue) — topología de despliegue por ambiente
