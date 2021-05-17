**RabbitMQ**
 - Notification, persistence, Heartbeat & load Balancing can be obtained by queues
 - It is one of Advanceed Messege Queueing protocol
***
**Components**
* Producer
Sending message with Routing key
* Exchange
Connects with Queue with Binding & Binding Key of the Queue
* Types of Exchange
1. Fan out - to all Queue Exists
2. Direct - Routing & Binding Key is checked
3. Topic - Partial checking between Both Keys
4. Header - Routing Key is ignored completely and sends message according to Header
5. Default (Nameless) - Routing Key is Matched with Queue Name
* Queue
* Consumer

- [RabbitMQ Architecture ](https://lucid.app/lucidchart/invitations/accept/inv_0016d15c-4f3a-4c52-bda8-5772dbfc9a4f)

***

**How TO IMPLEMENT RabbitMQ**

* Pre-requisite - **Erlang needs to be installed**

* Add RabbitMQ Repository to Ubuntu
1.  `sudo apt update && sudo apt install wget -y`
2.  `sudo apt install apt-transport-https -y`
3.  `wget -O- https://dl.bintray.com/rabbitmq/Keys/rabbitmq-release-signing-key.asc | sudo apt-key add -`
4.  `wget -O- https://www.rabbitmq.com/rabbitmq-release-signing-key.asc | sudo apt-key add -`
5.  `echo "deb https://dl.bintray.com/rabbitmq-erlang/debian bionic erlang-22.x" | sudo tee /etc/apt/sources.list.d/rabbitmq.list`

* Install RabbitMQ Server
sudo apt update
sudo apt install rabbitmq-server

**ONCE IT IS INSTALLED USE THE FOLLOWING COMMAND TO CHECK IT'S STATUS**
1. `systemctl status  rabbitmq-server.service`

**Use the following command to enable it (bring up while Boot)**
1. `systemctl enable rabbitmq-server`

* Enable the RabbitMQ Management Dashboard
1. `rabbitmq-plugins enable rabbitmq_management`
2. `netstat -tunelp | grep 15672` - **Use this command to check RabbitMQ is running on port 15672**

* Create a User & give **Admin Privileges** to login to Dashboard
1. `rabbitmqctl add_user admin StrongPassword`
2. `rabbitmqctl set_user_tags admin administrator`


***

* `http://IP:15672` - to check RabbitMQ dashboard
**Don't use https:// by default browser will load it on https, at that time it will show ERR**