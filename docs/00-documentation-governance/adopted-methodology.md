<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Metodología Adoptada

**Autor:** Equipo SomnGuard
**Estado:** Estable
**Fecha:** 2026-08-19
**Última actualización:** 2026-08-19

</div>

</div>

---

## 1. Resumen ejecutivo

El proyecto SomnGuard adopta **Scrum** como metodología ágil de trabajo. El enfoque se centra en entregas iterativas cada sprint (1 semana, ajustable según necesidad), validación frecuente con el equipo, y mejora continua a través de ceremonias esenciales: Sprint Planning y Sprint Review.

## 2. Principios

- Entregas iterativas e incrementales cada sprint.
- Colaboración activa del equipo completo.
- Transparencia sobre el estado de tareas y blockers.
- Mejora continua: feedback del equipo en cada sprint.
- Flexibilidad: ajustes en la duración del sprint si es necesario.

## 3. Ciclo de vida y cadencia

### Duración del sprint

- **Estándar:** 1 semana (flexible según necesidad).
- **Inicio:** Lunes (Sprint Planning).
- **Fin:** Viernes de la misma semana (Sprint Review).

### Eventos principales por sprint

1. **Sprint Planning (Inicio del sprint)**
   - Duración: 1 a 2 horas
   - Participantes: todo el equipo
   - Objetivo: seleccionar historias de usuario (HUs) a trabajar, asignar responsables, definir subtareas si aplica
   - Output: Sprint Backlog comprometido


2. **Sprint Review (Fin del sprint)**
   - Duración: 1 hora
   - Participantes: equipo
   - Objetivo: demostrar las HUs completadas, recoger feedback y definir acciones de mejora
   - Output: feedback y acciones de mejora para el siguiente sprint

## 4. Roles y responsabilidades

| Rol | Persona(s) | Responsabilidades |
|-----|-----------|------------------|
| **Líder Técnico** | Cristian Javier Palma Sotto | Coordinación, decisiones técnicas, revisión de PRs, eliminación de blockers |
| **Desarrollador Full-Stack** | Cristian Javier Palma Sotto, Juan Carlos Jurado Castañeda, Johan Steven Rodriguez Charry, Brayan Alberto Perdomo | Implementación de HUs, pruebas locales, estimaciones, feedback técnico |

**Nota:** No hay Product Owner formal aún (pregunta abierta Q-003 en `15-project-control/open-questions.md`). El Líder Técnico actúa como coordinador central, el equipo participa en decisiones sobre priorización y Cristian Javier Palma Sotto también participa como desarrollador full-stack.

## 5. Artefactos

- **Product Backlog:** lista de todas las HUs y requisitos pendientes, priorizada por el Líder Técnico.
- **Sprint Backlog:** HUs seleccionadas para el sprint actual, con subtareas asignadas.
- **Incremento:** código funcional entregable al final del sprint, integrado a `develop` mediante PR revisado. La validación y promoción a `qa`/`main` se realizan después como proceso de release.
- **Actas de Sprint:** resumen de acuerdos, compromisos y decisiones de cada sprint planning y review.

## 6. Historias de usuario y criterios de aceptación

### Formato de HU

```
Código: HU-<REPO>-NNN - Nombre/Descripción
Título: [Descripción breve]

Como <persona/rol>, quiero <acción>, para <beneficio>.

Criterios de aceptación:
- [ ] Criterio 1
- [ ] Criterio 2
- [ ] Criterio 3

Notas:
- Consideraciones técnicas o dependencias
```

### Criterios de aceptación

- **Claros:** descriptos en lenguaje comprensible
- **Verificables:** se pueden probar y evaluar objetivamente
- **Automatizables:** preferentemente validables mediante tests o checklist

### Subtareas

Cada HU puede desglosarse en subtareas para facilitar el seguimiento:

- Ejemplo: HU-API-001 Backend modular
  - [ ] Estructura de proyecto Java (Spring Boot) inicializada
  - [ ] Configuración de dependencias principales
  - [ ] Primera clase/módulo de ejemplo
  - [ ] Tests unitarios básicos

## 7. Definition of Done (DoD)

Una historia se considera **completada** cuando cumple todos los siguientes criterios:

- Subtareas/criterios de aceptación cerrados
- Pull Request dirigida a `develop`, revisada y aprobada conforme a las reglas del repositorio
- Cambios integrados a `develop`
- Validación y promoción a `qa`/`main` registradas por el proceso de release, cuando apliquen
- Documentación mínima actualizada
- Verificación básica en entorno local

**Nota:** Las pruebas automatizadas se agregarán a DoD en sprints posteriores, según capacidad del equipo.

> Checklist detallada de completitud de documentos en [definition-of-done.md](./definition-of-done.md).

## 8. Calidad y pruebas

La estrategia de pruebas por nivel y sus criterios están definidos en [`../11-quality-assurance/test-strategy.md`](../11-quality-assurance/test-strategy.md).

- Se iniciarán con pruebas unitarias básicas en módulos críticos (análisis visual, base de datos).
- La integración de CI/CD con GitHub Actions facilitará validaciones automáticas.

## 9. Integración y despliegue continuo

### Pipeline CI/CD

- **Herramienta:** GitHub Actions
- **Triggers:**
  - Build automático en cada push a ramas 
  - Tests (cuando estén disponibles)
  - Linters y análisis estático de código

### Flujo de integración y promoción

```text
rama de trabajo (creada desde develop) → PR revisado → develop
                                                   ↓
                                      promoción aprobada a QA
                                                   ↓
                                      promoción aprobada a main
```

- Todo PR apunta a `develop`; no se abren PR hacia `qa`, `staging` ni `main`.
- Las ramas de trabajo parten de `develop` y los cambios se integran allí después de completar los checks y revisiones.
- La validación de QA y la autorización de producción son gates del proceso de promoción posterior al merge; no cambian el destino del PR.
- El mecanismo técnico de promoción debe ser el aprobado y configurado en el repositorio. Esta metodología no presupone cherry-pick ni ramas por ambiente.

### Releases

- Versionado: `v{MAJOR}.{MINOR}.{PATCH}` (ej: v1.0.0)
- Changelog automático generado desde commits
- Artefactos empaquetados en `/releases/`

## 10. Gestión de riesgos

### Riesgos monitoreados

| Riesgo | Impacto | Mitigación |
|--------|---------|-----------|
| Privacidad y datos sensibles | Alto | Revisar normativa, tests de seguridad, auditoría |
| Dependencias de hardware no disponibles | Medio | Solicitud temprana, compra anticipada |
| Cambios de requisitos | Medio | Sesiones de refinement, feedback frecuente |

### Proceso de mitigación

- Identificar riesgos en Sprint Planning
- Asignar responsable de seguimiento
- Registrar en acta y revisar en Sprint Review

## 11. Documentación del proceso

Mantener actualizados:

- `adopted-methodology.md` — este documento
- `docs/15-project-control/01-meeting-minutes/` — actas de cada sprint
- `docs/05-architecture/` — decisiones técnicas y arquitectura

## 12. Herramientas

| Función | Herramienta |
|---------|------------|
| Gestión de backlog y tracking | GitHub Projects (board: https://github.com/orgs/SomnGuard/projects/1) |
| Repositorio y control de versiones | GitHub |
| CI/CD | GitHub Actions |
| Comunicación | Discord |
| Diseño y prototipos | Figma |
| Documentación | Markdown y otros formatos de texto compatibles |

## 13. Métricas de seguimiento

Por ahora se registrarán de forma manual:

- **Velocidad del sprint:** HUs completadas / HUs comprometidas (%)
- **Cumplimiento:** Historias que cumplieron DoD en el sprint
- **Blockers:** número de impedimentos reportados y tiempo de resolución
- **Calidad:** defectos encontrados post-sprint (a reportar en futuro)

Se formalizará seguimiento automático cuando CI/CD esté maduro.

---

**Vigencia:** A partir del 2026-04-12

_Última actualización: 2026-08-19_
