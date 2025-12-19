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

> Préparer les droits + dossiers (host)
```bash
mkdir -p data/checkpoints/silver_sensor_data_kafka data/delta/silver
chmod -R a+rwX data
```

> lancer un job dans un premier terminal
```bash
docker exec -it spark /opt/spark/bin/spark-submit \
  --master spark://localhost:7077 \
  --packages io.delta:delta-spark_2.12:3.2.0,org.apache.spark:spark-sql-kafka-0-10_2.12:3.5.1 \
  --conf "spark.jars.ivy=/tmp/ivy2" \
  --conf "spark.sql.extensions=io.delta.sql.DeltaSparkSessionExtension" \
  --conf "spark.sql.catalog.spark_catalog=org.apache.spark.sql.delta.catalog.DeltaCatalog" \
  /opt/spark/work-dir/jobs/silver_from_kafka_streaming.py
```
**Note :** on voit les jobs avancer dans l'interface de Spark il ne faut pas qu'il soit au statut "completed"

> lancer des messages fictifs dans un deuxième terminal :
```bash
docker exec -it kafka kafka-console-producer \
  --bootstrap-server kafka:9092 \
  --topic iot_sensor
```
```json
docker exec -it kafka kafka-console-producer \
{"sensor_id":"S-701","temperature":22.5,"humidity":39.9,"event_time":"2025-12-19 10:00:00"}
{"sensor_id":"S-702","temperature":30.8,"humidity":29.1,"event_time":"2025-12-19 10:00:02"}
```