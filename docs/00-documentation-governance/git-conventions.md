<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Convenciones de git

**Estado:** En progreso
**Fecha:** 2026-08-19

</div>

</div>

## Flujo de integración y ramas protegidas

El flujo operativo vigente para SomnGuard usa `develop` como único destino de Pull Requests:

1. Crear toda rama de trabajo desde la versión actualizada de `develop`.
2. Abrir el PR de esa rama hacia `develop`.
3. Completar revisión, aprobaciones y checks requeridos antes de integrar.
4. Después de la integración, promover la versión aprobada por el proceso de ambientes `develop → qa → main`.

No se abren PR con destino `qa`, `staging` ni `main`. La promoción entre ambientes es un proceso de release/despliegue posterior al merge a `develop`, no una segunda ruta de PR. El mecanismo técnico para actualizar cada ambiente debe seguir la automatización y permisos configurados en cada repositorio; esta guía no prescribe cherry-pick ni un mecanismo que no esté verificado.

| Rama/ambiente | Propósito | Regla de cambios |
|---------------|-----------|------------------|
| `develop` | Integración de trabajo en desarrollo | Recibe PRs desde ramas creadas a partir de `develop`; no se modifica directamente. |
| `qa` | Validación previa al release | Se actualiza mediante la promoción aprobada desde `develop`; no recibe PRs. |
| `staging` | Ambiente previo a producción, si está configurado | Se actualiza por el proceso de promoción aprobado; no recibe PRs. |
| `main` | Producción / documentación estable | Se actualiza después de validar QA y aprobar el release; no recibe PRs. |

## Ramas documentales

| Tipo de rama | Cuándo usarla | Ejemplo | Tipo de commit |
|--------------|---------------|---------|----------------|
| `feat` | Documento nuevo | `feat/doc-api-guidelines` | `docs` |
| `fix` | Corrección de contenido | `fix/doc-scope` | `fix` |
| `chore` | Reorganización o renombrado | `chore/doc-move-adr-003` | `chore` |
| `docs` | Actualización de documento existente | `docs/doc-module-catalog` | `docs` |

Crear estas ramas desde `develop` y dirigir su PR a `develop`. El tipo de rama describe intención. El tipo del commit sigue Conventional Commits: aunque la rama se llame `feat/*`, los commits dentro del repositorio documental usan `docs` (no `feat`), según los tipos permitidos más abajo.

## Ramas por historia de usuario

Cada HU se desarrolla en una rama basada en `develop`; no se crean ramas `hu-*` separadas para apuntar PR a cada ambiente.

| Caso | Rama base | Formato | Ejemplo |
|------|-----------|---------|---------|
| Desarrollo de HU | `develop` | `hu-<repo>-###-dev` | `hu-api-012-dev` |
| Validación en QA | — | Sin rama/PR por ambiente | Se realiza después del merge a `develop`, según el plan de pruebas de QA. |
| Publicación a producción | — | Sin rama/PR por ambiente | Se realiza después de validar QA y aprobar el release. |

El prefijo `<repo>` corresponde a la HU (DEVICE, API, DB, APP, PORTAL — ver `agile-conventions.md`). Las ramas `hu-*` son un caso especial para trazabilidad por historia; también deben partir de `develop` y su PR debe apuntar a `develop`.

## Flujo de trabajo hacia develop

```bash
git switch develop
git pull origin develop
git switch -c hu-api-012-dev

git add <archivos>
git commit -m "docs(04-requirements): add user story for event ingestion"
git push origin hu-api-012-dev
```

Abrir el PR de `hu-api-012-dev` hacia `develop`. Esperar checks y las aprobaciones requeridas antes de fusionar.

## Promoción entre ambientes

El orden de ambientes es `develop → qa → main`. Una vez integrados y revisados los cambios en `develop`, QA valida la versión que se promueve y el responsable del release autoriza la salida a producción. No se abren PR hacia `qa`, `staging` o `main`.

La documentación disponible no confirma un mecanismo único de promoción (por ejemplo, despliegue de artefacto, etiqueta o actualización de referencia). Se debe usar el mecanismo configurado y aprobado para el repositorio; no copiar commits ni ejecutar cherry-pick de forma improvisada. Registrar versión, commit y evidencia de cada ambiente en el proceso de release.

## Conventional Commits

Formato obligatorio:

```text
<type>(NN-section): short description in English
```

Tipos permitidos:

| Tipo | Uso |
|------|-----|
| `docs` | Crear o actualizar documentación |
| `fix` | Corregir contenido incorrecto |
| `chore` | Mover, renombrar, reordenar o actualizar metadatos |
| `refactor` | Reestructurar documentación sin cambiar significado |

No usar `feat`, `style`, `test`, `perf`, `build` ni `ci` para commits de este repositorio documental.

Ejemplos:

```bash
docs(04-requirements): add traceability matrix
docs(09-modules): register auth module
fix(01-project-context): clarify project scope
chore(08-uml): export sequence diagrams to PNG
refactor(00-documentation-governance): split contribution rules by topic
```

## Reglas de commits

- La descripción del commit va en inglés.
- El contenido de los documentos puede estar en español.
- Los commits deben ser pequeños y trazables.
- Si se documentan varios módulos, usar un commit por módulo cuando sea posible.
- No mezclar cambios funcionales de varias secciones sin razón clara.

Ante un error crítico detectado en `main`, conservar el mismo flujo de integración y priorizar su revisión y promoción:

| Caso | Rama base | Formato | Ejemplo |
|------|-----------|---------|---------|
| Corrección urgente en documentación estable | `develop` | `fix/doc-<descripcion>` | `fix/doc-broken-api-contract` |
