# Welcome to the New Years ResolutionBot wiki! #

## Database tables structure

As mentioned in the repo [README.MD]https://github.com/TechWiz-3/newYearsResolutionBot#readme)  
+----------+-------------+------+-----+---------+----------------+  
| Field    | Type        | Null | Key | Default | Extra          |  
+----------+-------------+------+-----+---------+----------------+  
| id       | int         | NO   | PRI | NULL    | auto_increment |  
| user     | varchar(50) | YES  |     | NULL    |                |  
| goals    | tinytext    | YES  |     | NULL    |                |  
| status   | tinyint(1)  | YES  |     | NULL    |                |  
| userId   | varchar(50) | YES  |     | NULL    |                |  
| serverId | varchar(50) | YES  |     | NULL    |                |  
+----------+-------------+------+-----+---------+----------------+  