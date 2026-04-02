# Instances

> pour un meilleur affichage de `$docker ps` :
```bash
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
# BDD Postgres

> pour entrer dans une NDD dans une instance docker :

```bash
docker exec -it <docker instance> psql -U <user> -d <DB create by docker>
```

## une fois connecté

> sortir
```postgres
\q
```

> voir tous les schémas
```postgres
\dn
```

> voir toutes les tables d'un schéma (exemple public)
```postgres
\dt public.*
```

> voir tous les schémas
```postgres
\dt *.*
```

> voir tous les utililsateurs
```postgres
\du
```