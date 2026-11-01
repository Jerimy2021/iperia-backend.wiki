# Convenciones de Git

## Ramas

- `main` — producción. Protegida. Solo recibe merges desde `develop` vía PR.
- `develop` — integración. Rama por defecto del repo. Protegida. Toda rama nueva sale de aquí.

```
feat/<descripcion>       nueva funcionalidad
fix/<descripcion>        corrección de bug
chore/<descripcion>      mantenimiento, configuración, dependencias
refactor/<descripcion>   cambio de estructura interna sin alterar comportamiento
```

**No crear una rama a partir de otra rama feature.** Siempre desde `develop` actualizado:

```
git checkout develop
git pull
git checkout -b feat/mi-feature
```

## Reglas de protección activas (main y develop)

- Nada de push directo: todo cambio entra por Pull Request.
- Mínimo 1 review aprobado, y debe ser de un *code owner* (ver `.github/CODEOWNERS` — por ahora el jefe de proyecto revisa todo).
- El check de CI (`build-and-test`) tiene que estar en verde y la rama tiene que estar actualizada contra la base antes de mergear.
- No se permite force-push ni borrar `main`/`develop`.

## Mensajes de commit

[Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<scope opcional>): <descripción corta en imperativo>
```

Tipos: `feat`, `fix`, `chore`, `refactor`, `test`, `docs`.

Ejemplos:
- `feat(auth): agregar login con JWT`
- `fix(auth): corregir validación de rol en UsersController`

## Pull Requests

- Usa la plantilla de `.github/pull_request_template.md` (se aplica automáticamente).
- PRs chicos, una sola cosa por PR. Si tu rama acumula varios commits de features distintas, sepáralos en PRs distintos antes de pedir review.
- Antes de abrir el PR: `dotnet build && dotnet test` deben pasar en local.
