# iperia-backend

API de IperIA: autenticación, evidencias, IPERC, órdenes de trabajo, auditoría y notificaciones.

Backend en **.NET 10**, pensado para desplegarse como **serverless en AWS**, con **PostgreSQL** como base de datos.

## Páginas

- [Sprint 1](Sprint-1) — tareas de esta semana
- [Arquitectura](Arquitectura)
- [Convenciones de Git](Convenciones-de-Git)
- [Entorno de desarrollo](Entorno-de-desarrollo)
- [Roadmap AWS Serverless](Roadmap-AWS-Serverless)

## Estado actual (2026-11-01)

- Arquitectura hexagonal implementada: `Domain` / `Application` / `Infrastructure` / `Api`.
- Auth completo: registro, login con JWT, roles y autorización por endpoint.
- PostgreSQL vía EF Core + Docker Compose para desarrollo local.
- CI en GitHub Actions (build + test en cada PR).
- Ramas protegidas: `main` (producción) y `develop` (integración), con review obligatorio y CI en verde antes de mergear.
