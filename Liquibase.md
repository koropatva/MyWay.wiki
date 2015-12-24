Liquibase is a framework for working synchronized databases. 

How it works:
* For adding new changes to db:
 * create new ```changelog``` file to ```myway/src/main/resources/db/changelogs/```
 * !!! Carefully all database properties will be getting from the ```mysql/src/main/resources/database.properties```, so check url before run the next command
 * run ```gradle migrate``` in the mysql folder
 * ```liquibase``` automatically introduced all new modifications from the ```changelogs``` folder to selected enviroument