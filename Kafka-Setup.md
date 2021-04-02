# Prerquisites
* Linux machine to setup Kafka brokers(For Windows 10 users, follow the instructions to install WSL: https://docs.microsoft.com/en-us/windows/wsl/install-win10)
* Kafka Binary from https://kafka.apache.org/downloads 
* JDK
* Scala SDK

# Installing Kafka binary
To install Kafka binary on linux server, you can either download the package or execute below command directly from bash. Please note, the instructions are with 2.7.0 version, but should not differ for later versions. You can download latest stable version.

`wget https://apache.claz.org/kafka/2.7.0/kafka_2.13-2.7.0.tgz`

After executing above command, the binary will be downloaded to your system. You shall see below logs:

