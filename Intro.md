This project was created to cover quite common requirement to monitor various databases using Zabbix

While there is a number of ways to do database monitoring (LLC, DBforBix and so on) they have pluses and minuses and this project allows to overcome some limitations of available infrastructure, especially in multi domain configuration

It was decided to use remote connect to database (opposite to installing agent on each database host) as it helps to simplify installation and decrease further maintenance activities. Remote access prevents proper automated discovery of database, however it can be rectified by creating additional scripts which will use Zabbix REST API and loading data from existing sources (CMDB, Excel etc), see zbxutil/bin/zbxloader for loading from CSV file

Zabbix Server can be integrated with Grafana to represent data in more visible form. This project has tags for triggers which can be used for traffic light representation of Zabbix services, see zbxutil/bin/svcupdater.ps1

Please feel free to contact me if you have any questions