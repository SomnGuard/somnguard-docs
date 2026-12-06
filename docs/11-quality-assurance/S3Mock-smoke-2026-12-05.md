# Evidencia S3 local — S3Mock

**Fecha:** 2026-12-05 (America/Bogota)
**Alcance:** smoke test local de compatibilidad S3; no es una prueba de producción.

## Entorno

- Imagen: `adobe/s3mock:4.12.4`.
- Proyecto Compose aislado: `somnguard-s11-s3-20261205`.
- Bucket: `somnguard-evidence`.
- Persistencia: volumen dedicado `somnguard-s11-s3-20261205_s3mock-data`.
- Se usaron credenciales ficticias de prueba solo para el cliente local; no se consultaron ni copiaron secretos del proyecto.

## Resultado observado

Se escribió el objeto de prueba `s11-verification/2026-12-05/s3-smoke.txt`. Las operaciones PUT, HEAD, GET y listado terminaron correctamente. Después de detener y volver a iniciar el contenedor, el mismo objeto se pudo leer desde el volumen persistente.

- Tamaño leído: 50 bytes.
- SHA-256 del GET posterior al reinicio: `B03B2E030D9DD528844E3BABE5CA8F5750A4CDA6EFC45FEED7295465B1A896A1`.
- ETag de S3Mock: `07963af0c0279f3966006354bd0f2e14`.

## Evidencia primaria y límites

El resultado se cotejó con el registro técnico de la actividad archivado en la bitácora diaria, en `evidencias de actividades/05-dic-2026/S11/S11-s3mock-put-get-persistence-2026-12-05.md`. El archivo descargado después del reinicio se conservó temporalmente durante la prueba; no se publica como evidencia binaria en este repositorio.

Esto demuestra operaciones básicas de almacenamiento compatible con S3 y persistencia del volumen de S3Mock en un entorno local. No demuestra integración con SomnGuard API o UI, autorización real, funcionamiento de SeaweedFS, despliegue limpio, respaldo ni restauración.
