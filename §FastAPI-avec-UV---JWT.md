```
uv init
```
```
uv add fastapi uvicorn python-multipart docling
```
```
uv add python-jose[cryptography] passlib[bcrypt]               
```
> forcé une version safe pour la génération d'un hash de pwd : 
```
uv add "bcrypt==4.0.1"
```
```
uv pip list | grep -E "jose|passlib|bcrypt"
```
> génération d'un hash de pwd avec mot de passe <= 72 caractères : 
```
uv run python -c "from passlib.context import CryptContext; print(CryptContext(schemes=['bcrypt'], deprecated='auto').hash('SuperSecret123!'))"
"
```
```
uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```