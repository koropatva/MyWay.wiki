Liquibase is a framework for working synchronized databases. 

How it works:
* For adding new changes to db:
 * create new ```changelog``` file to ```myway/src/main/resources/db/changelogs/```
  * file should be present in the folder with name ```yyyy-MM```, where yyyy - current year, MM - current month
  * file name should ends with ```-dd``` where dd - current day
  * If file is presents you should modify current file and add new ```changeSet``` where id = ```HH:mm``` and author = your nickname
 * !!! Carefully all database properties will be getting from the ```mysql/src/main/resources/database.properties```, so check url before run the next command
 * run ```gradle migrate``` in the mysql folder
 * ```liquibase``` automatically introduced all new modifications from the ```changelogs``` folder to selected enviroument