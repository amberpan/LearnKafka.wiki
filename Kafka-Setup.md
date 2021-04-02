## Prerequisites
* Kafka Binary 
* JDK
* Scala SDK

***

## Installing Kafka binary
To install Kafka binary on linux server, you can either download the package or execute below command directly from bash. Please note, the instructions are with 2.7.0 version, but should not differ for later versions. You can download latest stable version.

1. Download latest version from Apache https://kafka.apache.org/downloads.

> `wget https://apache.claz.org/kafka/2.7.0/kafka_2.13-2.7.0.tgz`

2. Extract the contents of the package using below command. This can be put on any directory

> `tar -xvzf kafka_2.13-2.7.0.tgz`

***

## Useful scripts to trigger kafka functionalities(packaged)
> * **Start Zookeeper Server:** `bin/zookeeper-server-start.sh config/zookeeper.properties`
> * **Start Kafka Server:** `bin/kafka-server-start.sh config/server.properties`
> * **Create Kafka Topic:** `bin/kafka-topics.sh --create --topic my_topic --zookeeper localhost:2181 --partitions 1 --rep
lication-factor 1`
> * **List Kafka Topics:** `bin/kafka-topics.sh --list --zookeeper localhost:2181`
> * **Start Producer:** `bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic my_topic`
> * **Start Consumer**(listen messages from beginning if some are already published before consumer was up): `bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic my_topic --from-begin
ning`
> * **Directory for topic logs:** `/tmp/kafka-logs/my_topic-0` Log sample:

> `B��R,x���x����������������� HelloWorld:Y��x�<Lx�<L��������������HiH1ջ�x�^Ax�a���������������Ping�Ping<]U�lx�e?x�e?��������������Ping>p��x���x�����������������
                                                   Yo!!!!`

***

## How to bring up multiple brokers on same host with packaged scripts?
To bring up multiple brokers on the same server, you need to provide unique log directory and port number.
* Create multiple copies of `config/server.properties` file and update `log.dirs` with unique location per broker
* You also need to provide unique port, to do that, either add an entry to properties file like `port=9091` or while bringing up server using command, provide port number like below:

`bin/kafka-server-start.sh config/server-3.properties --override port=9093`

