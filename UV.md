```
uv init
```
> Ça crée la structure de projet + un pyproject.toml de base.

```
uv add fastapi uvicorn python-multipart docling
```
> Ajout des dépendances

```
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```
> lance en local un fastapi

```
uv lock
```
> Ça fige les versions exactes pour que local/CI soient cohérents.