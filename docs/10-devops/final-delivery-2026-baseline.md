<div style="display:flex; align-items:center; justify-content:space-between;">

<div>
<img src="../../assets/icons/logo-somnguard.png" width="140"/>
</div>

<div align="right">

# SOMNGUARD

## Línea base `final-delivery-2026`

**Estado:** Estable como referencia de repositorios  
**Fecha de verificación:** 2026-12-04

</div>

</div>

## Alcance

El 4 de diciembre de 2026 se consultaron los tags y la rama `main` de los seis repositorios que componen la solución: API, base de datos, dispositivo, portal, app móvil y documentación. Cada repositorio tiene un tag anotado llamado `final-delivery-2026`. En los seis, el tag apunta al mismo commit que `main` en la fecha de consulta.

| Repositorio | Tag anotado (UTC) | Commit al que apunta; coincide con `main` | Tag |
|---|---|---|---|
| API | 2026-11-09 02:41:52 | `a80b4a9b7c972c38f837378334e721e70147530f` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-api/tree/final-delivery-2026) |
| DB | 2026-11-05 20:10:17 | `e1af032352d114181392583a458a672585a5b127` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-db/tree/final-delivery-2026) |
| Device | 2026-11-09 02:41:56 | `176976c9ebf7c56c9f627d49612647928207d6b8` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-device/tree/final-delivery-2026) |
| Portal | 2026-11-09 02:41:57 | `2d28138df09eb980902533a2ce90c1c319adc661` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-portal/tree/final-delivery-2026) |
| App móvil | 2026-11-09 02:41:54 | `9057988d8d769e3a69c9f0319dbba14112c82611` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-app/tree/final-delivery-2026) |
| Documentación | 2026-11-05 20:11:34 | `2bc61dda553075642c62ef7ea35b8fb61d36b0dd` | [final-delivery-2026](https://github.com/SomnGuard/somnguard-docs/tree/final-delivery-2026) |

## Qué identifica y qué no

- Es una **línea base coordinada de seis repositorios**, no un único SHA compartido: cada repositorio conserva su historia y su commit propio.
- Los seis tags resuelven al `main` consultado el 2026-12-04. Esto permite fijar una referencia reproducible para contrastar documentos y componentes.
- La etiqueta por sí sola no acredita que cada flujo se haya probado en un mismo entorno integrado ni que cada captura corresponda a esa revisión.
- No se encontraron objetos **GitHub Releases** publicados en esos seis repositorios. El tag no implica que exista un paquete de release descargable.
- Las ramas `develop`, `qa` y las ramas de trabajo pueden contener cambios distintos. Esta referencia no incluye PRs abiertos ni afirma que esos cambios hayan sido aprobados o desplegados.

Para documentar los workflows y las diferencias entre CI, promoción y despliegue, consulte [Estrategia de CI/CD](./ci-cd-strategy.md) y [Ambientes](./environments.md). La captura de la interfaz debe indicar su propia fecha y ambiente; no se debe atribuir automáticamente a esta línea base.
