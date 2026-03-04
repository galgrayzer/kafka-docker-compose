# Docker Compose for Kafka 3+
This project is built for runing Kafka cluster using docker compose. The cluster will have the following properties:

1. 3 brokers & 3 controllers
2. SASL_PLAINTEXT listeners opens on ports 9092,9093,9094 (one per broker)
3. SCRAM admin user with the following credentials: admin:admin-secret
4. Acls with StandardAuthorizer

## Start Kafka
1. First decide on kafka version to use (default is latest) and change the containers images.
2. Set the environment variable `ADVERTISED_IP` to the local ip or host that is hosting the cluster. For windows users you can use `set ADVERTISED_IP=<HOST>` and linux `export ADVERTISED_IP=<HOST>`.
3. Run `docker compose up -d` to start the Kafka cluster.

## Start Conduktor
1. Run `docker compose -f conduktor-compose.yaml up -d` to start Conduktor Console.
