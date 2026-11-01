# Entorno de desarrollo

## Requisitos

- [Nix](https://nixos.org/download) con flakes habilitados.
- [direnv](https://direnv.net/) (opcional pero recomendado).
- Docker (para levantar PostgreSQL local).

## Setup

```
git clone git@github.com:Jerimy2021/iperia-backend.git
cd iperia-backend
direnv allow        # si usas direnv, carga el entorno solo
# o manualmente:
nix develop
```

El `flake.nix` del repo instala: .NET 10 SDK, GitHub CLI (`gh`), AWS CLI v2, cliente de PostgreSQL (`psql`).

## Base de datos

```
docker compose up -d
```

Levanta PostgreSQL 17 en `localhost:5434` (DB `iperia`, user `iperia`). El puerto 5434 es a propósito, para no chocar con un Postgres local en 5432.

Connection string de desarrollo ya está en `appsettings.Development.json`.

## Build y test

```
dotnet build
dotnet test
```

## Correr la API

```
dotnet run --project src/Iperia.Api
```

Swagger disponible en `/swagger` en entorno de desarrollo. Al iniciar en desarrollo se siembra un usuario admin (ver `SeedAdmin` en `appsettings.Development.json`).
