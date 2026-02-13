# docker-container
docker container for running Kafka and Zookeeper.

Create a Producer and a Consumer and send/receive messages in real time.


### Docker commands

* login to the kafka container

      docker exec -it <container_id> /bin/bash

* check all the Kafka options

      cd /opt/kafka/bin
      ls

![img.png](img.png)

* create a Kafka Topic

      ./kafka-topics.sh --create --topic test-topic --bootstrap-server localhost:9092 --replication-factor 1 --partitions 1

* run Kafka Producer
    
      ./kafka-console-producer.sh --topic test-topic --bootstrap-server localhost:9092

* run Kafka Consumer
     
  Open a new terminal and connect to the kafka container and navigate to /opt/kafka/bin/ folder
      
      ./kafka-console-consumer.sh --topic test-topic --bootstrap-server localhost:9092 --from-beginning

* once Producer and Consumer services running, we can test by sending messages from producer and the consumer will be recieving the messages in real time.