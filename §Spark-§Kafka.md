Mes projets sont principalement dockerisés. [Voir le docker-compose.yml ici](https://github.com/ChristianPRO1982/memo-commandes/wiki/%C2%A7Spark-%C2%A7Kafka-%E2%80%90-docker%E2%80%90compose.yml)

> Vérif que Spark voit bien ton repo (bind mount)
```bash
docker exec -it spark bash -lc "ls -la /opt/spark/work-dir && ls -la /opt/spark/work-dir/jobs | head"
```

> lancement des interfaces
* [Spark Master at spark://0.0.0.0:7077 - localhost:8080](http://localhost:8080/)
* [UI for Apache Kafka - localhost:8081](http://localhost:8081/)