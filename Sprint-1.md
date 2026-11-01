# Sprint 1

Semana del 2026-11-02. Camino crítico: auth completo → evidencias → IPERC → inferencia → despliegue. Todo el trabajo nuevo usa **PostgreSQL** (no DynamoDB) y apunta a **AWS Lambda vía Serverless Framework** (no App Runner) — ver [Roadmap AWS Serverless](Roadmap-AWS-Serverless). El target framework del proyecto es **.NET 10**.

## Orden de trabajo

Un PR por issue, en este orden (cada uno depende del anterior):

1. [#12 — feat(auth): actualizar roles a OPERARIO, SUPERVISOR, GERENCIA_EHS, BRIGADISTA](https://github.com/Jerimy2021/iperia-backend/issues/12)
2. [#13 — feat(auth): logout con revocación de token](https://github.com/Jerimy2021/iperia-backend/issues/13)
3. [#14 — feat(evidencias): subir evidencia a S3 con metadatos](https://github.com/Jerimy2021/iperia-backend/issues/14)
4. [#15 — feat(iperc): modelo de datos y cálculo de riesgo R = P × S](https://github.com/Jerimy2021/iperia-backend/issues/15)
5. [#16 — feat(inferencia): integración con el servicio de visión](https://github.com/Jerimy2021/iperia-backend/issues/16)
6. [#17 — chore(deploy): empaquetar y desplegar en AWS Lambda con Serverless Framework](https://github.com/Jerimy2021/iperia-backend/issues/17)
7. [#18 — chore(docs): colección de ejemplos y README actualizado](https://github.com/Jerimy2021/iperia-backend/issues/18)

Ver el milestone completo: [Sprint 1 en GitHub](https://github.com/Jerimy2021/iperia-backend/milestone/1).

## Reglas de negocio IPERC (para el issue #15)

- `riesgo = probabilidad × severidad`.
- Severidad (S), fija: Sin lesión = 0, Lesión no incapacitante = 2, Incapacitante temporal = 4, Incapacitante permanente = 6, Fatalidad = 8.
- La escala de **probabilidad** y los **umbrales de nivel** (ACEPTABLE, MODERADO, IMPORTANTE, INTOLERABLE) no están confirmados todavía — van en `config/iperc_matrix.json` marcados como pendientes de confirmar, nunca inventados ni hardcodeados en el código.

## Cómo trabajar cada issue

1. Rama desde `develop` actualizado: `feat/<descripcion>` o `chore/<descripcion>` según el issue (ver [Convenciones de Git](Convenciones-de-Git)).
2. Un commit por tarea relevante, formato Conventional Commits.
3. Antes de abrir el PR: `dotnet build && dotnet test` en limpio.
4. PR contra `develop` con la plantilla de `.github/pull_request_template.md`, referenciando el issue (`Closes #12`, etc.) para que se cierre solo al mergear.
5. El PR va a pedir mi review automáticamente (soy code owner) y tiene que pasar el check de CI — así me entero apenas hay algo listo para revisar, sin que tengas que avisarme aparte.

## Seguridad

- Nunca credenciales de AWS, connection strings reales ni secretos en el código. Variables de entorno / user-secrets en local.
- Repo público: cualquier archivo nuevo de config revisar antes de commitear que no tenga nada sensible.

## Qué no entra en este sprint

Órdenes de trabajo, hash/blockchain, sensores, MLOps, dashboard, notificaciones, PDF. No se arranca nada de eso todavía.
