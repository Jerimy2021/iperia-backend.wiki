# Roadmap AWS Serverless

## Estado actual

El backend hoy es un ASP.NET Core Web API tradicional: `Program.cs` arranca un `WebApplication`, con `Controllers` normales. Corre perfecto en local o en un contenedor, pero **todavía no está empaquetado para Lambda**. No hay `Amazon.Lambda.AspNetCoreServer`, ni plantilla SAM/CDK, ni Serverless Framework configurado en el repo.

Esto es intencional en esta etapa: primero se validó la arquitectura hexagonal y el dominio de Auth en local, antes de pagar el costo de adaptar a Lambda.

## Referencia de arquitectura objetivo

El proyecto `ssl-usil-movil-services` (otro proyecto del equipo) es el ejemplo a seguir para el patrón serverless en AWS con .NET:

- **Serverless Framework** (`sls deploy`) para definir y desplegar funciones Lambda + API Gateway.
- Cada dominio/servicio con su propio `serverless.yml` (o `serverless.dev.yml` / `serverless.prod.yml` separados por entorno).
- Pipeline de CI/CD con stages: test → build (publish + zip) → deploy por entorno, con el deploy a producción manual (gate humano).
- AWS CLI y Serverless Framework disponibles en el entorno de desarrollo (en este repo, vía `flake.nix`; en el proyecto de referencia, vía `npm install -g serverless` en el `devShell`).

## Pendiente para migrar iperia-backend a Lambda

1. Elegir empaquetado: `Amazon.Lambda.AspNetCoreServer` (adapta el Web API existente casi sin tocar controllers) vs. funciones Lambda individuales por caso de uso (más granular, más trabajo de reestructuración).
2. Definir `serverless.yml` (o CDK/SAM si se prefiere infra-as-code nativa de AWS en vez de Serverless Framework) con los recursos: Lambda, API Gateway, variables de entorno / Secrets Manager para connection string y JWT secret.
3. Base de datos: decidir si PostgreSQL corre en RDS (gestionado) o Aurora Serverless, y cómo maneja el pool de conexiones desde Lambda (ej. RDS Proxy).
4. CI/CD: agregar stage de build (publish + zip) y deploy por entorno en el workflow de GitHub Actions (hoy solo hay build + test).
5. Secrets: los `appsettings.Development.json` actuales son solo para local; en AWS deben venir de Secrets Manager / variables de entorno del Lambda, nunca commiteados.

Esta página se actualiza a medida que se tomen estas decisiones.
