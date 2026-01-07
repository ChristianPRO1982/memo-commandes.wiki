# Général
> Ça crée la structure de projet + un pyproject.toml de base : 
```
uv init
```
> Ajout des dépendances : 
```
uv add fastapi uvicorn python-multipart docling
```
> Ça fige les versions exactes pour que local/CI soient cohérents : 
```
uv lock
```

## FastAPI
> lance en local un fastapi : 
```
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

## Streamlit
```
uv run streamlit run app/main.py
```