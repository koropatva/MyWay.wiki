Steps to wake up project:
* Install java 1.8
* Install Gradle 1.10+
* Install git
* Install MySql 5.6.27+
* Clone git repo
* Run mysql server and create schema. Schema name should be equals schema name in the myway/src/main/resources/database.properties:db.url
* Run ```gradle migrate```
* Run ```gradle eclipse clean build```
* Run ```gradle bootRun```