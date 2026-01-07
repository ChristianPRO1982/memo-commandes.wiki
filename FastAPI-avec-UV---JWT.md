```
uv init
```
```
uv add fastapi uvicorn python-multipart docling
```
```
uv add python-jose[cryptography] passlib[bcrypt]               
```
```
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```