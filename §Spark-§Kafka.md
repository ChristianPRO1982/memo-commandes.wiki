Mes projets sont principalement dockerisés.

> Vérif que Spark voit bien ton repo (bind mount)
```bash
docker exec -it spark bash -lc "ls -la /opt/spark/work-dir && ls -la /opt/spark/work-dir/jobs | head"
```