Mes projets sont principalement dockerisés. [Voir le docker-compose.yml ici](https://github.com/ChristianPRO1982/memo-commandes/wiki/%C2%A7Spark-%C2%A7Kafka-%E2%80%90-docker%E2%80%90compose.yml)

> Vérif que Spark voit bien ton repo (bind mount)
```bash
docker exec -it spark bash -lc "ls -la /opt/spark/work-dir && ls -la /opt/spark/work-dir/jobs | head"
```

> lancement des interfaces
* [Spark Master at spark://0.0.0.0:7077 - localhost:8080](http://localhost:8080/)
* [UI for Apache Kafka - localhost:8081](http://localhost:8081/)

> Vérif Kafka OK + topic présent
```bash
docker exec -it kafka kafka-broker-api-versions --bootstrap-server kafka:9092 | head
docker exec -it kafka kafka-topics --bootstrap-server kafka:9092 --list
```
Si `iot_sensor` n’apparaît pas, recrée-le :
```bash
docker exec -it kafka kafka-topics --bootstrap-server kafka:9092 \
  --create --if-not-exists --topic iot_sensor --partitions 3 --replication-factor 1
```

Vérif “le piège classique” : Spark a-t-il un worker ?

Ouvre http://localhost:8080 et check :

Alive Workers: 1 (au moins)

Si tu vois 0, relance un worker :
```bash
docker exec -d spark /opt/spark/bin/spark-class org.apache.spark.deploy.worker.Worker \
  spark://localhost:7077 \
  --cores 2 \
  --memory 2g \
  --webui-port 8082
```