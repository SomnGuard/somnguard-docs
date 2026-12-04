<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Repositorio de documentación

**Estado:** En progreso
**Fecha:** 2026-08-19

</div>

</div>

SomnGuard es un sistema integral (software + hardware) para el monitoreo de somnolencia y fatiga al volante: un dispositivo Raspberry Pi con cámara detecta patrones de riesgo, emite alertas preventivas y registra evidencia, mientras una plataforma web y una app móvil permiten consultar eventos, alertas y analítica.

Este repositorio centraliza toda la documentación del proyecto, organizada en secciones numeradas dentro de `docs/`.

## Estructura

```
docs/
├── 00-documentation-governance/   # Normativa, metodología y reglas de documentación
├── 01-project-context/            # Contexto y cronograma
├── 02-domain/                     # Dominio del negocio: mapa de procesos
├── 03-product-definition/         # Definición del producto e investigación
├── 04-requirements/               # SRS, análisis y requisitos
├── 05-architecture/               # Arquitectura y decisiones (ADRs)
├── 06-data-architecture/          # Modelo de datos y diccionarios
├── 07-api-design/                 # Diseño de API
├── 08-uml/                        # Diagramas UML (fuentes y exportaciones)
├── 09-modules/                    # Catálogo de módulos del backend
├── 10-devops/                     # CI/CD y despliegue
├── 11-quality-assurance/          # Pruebas y calidad
├── 12-user-experience/            # UX/UI
├── 13-operations/                 # Operaciones
├── 14-training-and-adoption/      # Capacitación y adopción
├── 15-project-control/            # Actas y control del proyecto
├── 16-scientific-publications/    # Artículos científicos y entregables
└── 99-archive/                    # Documentación archivada o deprecada
```

## Cómo usar este repositorio

1. **Empieza por la gobernanza**: lee `docs/00-documentation-governance/README.md` para conocer las reglas de documentación, normativa y metodología.
2. **Requisitos**: revisa el SRS y las funcionalidades en `docs/04-requirements/`.
3. **Arquitectura**: consulta `docs/05-architecture/architecture-document.md` para el detalle técnico.
4. **Datos**: el modelo vigente está en `docs/06-data-architecture/` (MER y módulos/entidades).
5. **Diagramas**: los casos de uso y sus exportaciones están en `docs/08-uml/`.
6. **Módulos del backend**: consulta el catálogo en `docs/09-modules/module-catalog.md`.
7. **Control del proyecto**: actas y seguimiento en `docs/15-project-control/`.

## Archivos raíz

| Archivo | Descripción |
|---------|-------------|
| [CHANGELOG.md](./CHANGELOG.md) | Historial de cambios de este repositorio |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Guía para contribuir |
| [CODE_OF_CONDUCT.md](./CODE_OF_CONDUCT.md) | Código de conducta |
| [LICENSE](./LICENSE) | Licencia del proyecto |
| [.github/pull_request_template.md](./.github/pull_request_template.md) | Plantilla de pull request |
| [templates/](./templates/) | Plantillas reutilizables de documentos |
| [assets/](./assets/) | Recursos estáticos (logo, imágenes, exportaciones) |

## Formato de documentos

- **Markdown (`.md`)**: documentación textual y especificaciones.
- **Mermaid (`.mmd`)**: diagramas entidad-relación y casos de uso (fuentes editables).
- **PDF/DOCX/XLSX**: versiones de consulta o entrega de documentos oficiales.

## Historial

- **2026-09-05**: modelo 06 alineado a DDL real, contratos auth/UML a código y api-design, trazabilidad RF→HU real, Q-007/013/016 y TD-004/005/006 cerrados (ver `CHANGELOG.md`).
- **2026-09-04**: contratos device-API (`heartbeat`, `rotate-key`, sync two-phase), rename `04-requirements/`, licencia MIT (ver `CHANGELOG.md`).
- **2026-10-09**: se agregó la sección `16-scientific-publications/` con los PDF españoles del artículo SomnGuard en formatos IEEE, ACM y APA7.
- **2026-08-19**: estructura ampliada con plantillas reutilizables y documentos de proceso (gobernanza, dominio, producto, requisitos, operaciones, control de proyecto), alineados con la arquitectura hexagonal y las convenciones ágiles.
- **2026-08-16**: unificación de las estructuras anteriores en una sola, organizada por secciones y sin orientación a microservicios.

## Revisiones documentales (1–4 de diciembre de 2026)

- [Auditoría APA 7 y referencias del artículo](docs/16-scientific-publications/somnguard-edge-cloud/es/apa7-s8-audit-2026-12-01.md)
- [Reconciliación documental con la versión construida](docs/11-quality-assurance/s11-documentation-reconciliation-2026-12-01.md)
- [Auditoría general del repositorio](docs/00-documentation-governance/repository-audit-2026-12-02.md)
- [Línea base multi-repositorio `final-delivery-2026`](docs/10-devops/final-delivery-2026-baseline.md)
- [Análisis del manual técnico](docs/13-operations/analisis-manual-tecnico.md)
- [Análisis del manual de usuario](docs/14-training-and-adoption/analisis-manual-usuario.md)

**Declaración de uso de IA:** OpenAI Codex asistió en las revisiones S8/S11 del 1/12/2026, la auditoría de consistencia del 2/12/2026 y la búsqueda multi-repositorio del 4/12/2026, así como en la redacción de los informes enlazados. Esto no atribuye a IA documentos previos ni el trabajo de otros colaboradores.
