# Verificación local API → PostgreSQL → S3Mock — 6 de diciembre de 2026

## Alcance

Comprobación complementaria ejecutada después de la congelación del 4/12. Se levantaron una base PostgreSQL desechable, la API local y S3Mock en proyectos Docker aislados, usando datos y configuración sintéticos. No se leyeron archivos locales ignorados con credenciales.

## Resultado

- PostgreSQL nuevo aplicó 95 changesets Liquibase.
- Los 38 contratos de esquema seleccionados pasaron; ese porcentaje no es cobertura de código fuente.
- Actuator respondió UP, incluidos los componentes database y ping.
- La API aceptó un evento sintético y respondió con un ID confirmado.
- La subida de evidencia JPEG respondió HTTP 201.
- PostgreSQL contenía 1 fila del evento y 1 fila de evidencia para ese ID.
- S3Mock devolvió el objeto de 658 bytes; el SHA-256 de descarga coincidió con el de la subida: 18a3d6e671f33be59fd2828812d2633ca6dcc881d6b7f823487bc13fe2b62d6a.
- Registros: Actuator, conteo acotado de filas y hash están en la bitácora de evidencias del 6/12; no se guardan tokens ni contraseñas.

## Limitaciones

El dispositivo de prueba se activó como fixture directamente en la base desechable. Se llamó al API de telemetría de forma directa. Por tanto, no se valida el proceso normal de registro/claim del dispositivo, el acceso autenticado admin/user, la pantalla del portal, todos los flujos principales de usuario, SeaweedFS desplegado, backup/restauración ni el arranque integrado de todos los clientes. S3Mock es una implementación local de prueba, no el almacenamiento productivo. La prueba no debe presentarse como demostración completa de S1, S2 o S3.

La ejecución se realizó después del corte, así que no se cuenta como actividad completada antes del 4/12.

## Declaración de uso de IA

OpenAI Codex asistió en la preparación, ejecución y documentación de esta prueba local el 6 de diciembre de 2026. El evento, el dispositivo y la imagen son datos sintéticos.
