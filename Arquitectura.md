# Arquitectura

Arquitectura hexagonal (ports & adapters). Cada capa es un proyecto de la solución:

```
src/
  Iperia.Domain/          entidades, value objects, excepciones de dominio. Sin dependencias externas.
  Iperia.Application/     casos de uso + puertos (Ports/In, Ports/Out). Define contratos, no implementaciones.
  Iperia.Infrastructure/  implementa los puertos: EF Core (PostgreSQL), JWT, hashing de passwords, repositorios.
  Iperia.Api/             adaptador de entrada HTTP: controllers, DI wiring, autenticación, manejo de errores.
tests/
  Iperia.Tests/           incluye ArchitectureTests.cs, que valida que las dependencias entre capas no se rompan.
```

Regla de dependencia: `Domain` no depende de nadie. `Application` depende solo de `Domain`. `Infrastructure` y `Api` dependen de `Application` (y de `Domain` indirectamente), nunca al revés. `ArchitectureTests.cs` lo verifica automáticamente — si se rompe, el PR falla en CI.

## Dominios funcionales

- **Auth**: registro de usuarios, login con JWT, roles (`Role.cs`) y autorización por endpoint (`Policies.cs`).
- Pendientes (según el alcance del proyecto): evidencias, IPERC, órdenes de trabajo, auditoría, notificaciones — cada uno debería seguir el mismo patrón de capas que `Auth`.

## Base de datos

PostgreSQL 17, acceso vía EF Core (`IperiaDbContext`, migraciones en `Infrastructure/Persistence/Migrations`). En desarrollo local corre en Docker (ver [Entorno de desarrollo](Entorno-de-desarrollo)).

## Despliegue objetivo

El código hoy es un ASP.NET Core Web API clásico (`Program.cs` con `WebApplication`, controllers). El objetivo del proyecto es correr **serverless en AWS** — ver [Roadmap AWS Serverless](Roadmap-AWS-Serverless) para el plan de migración.
