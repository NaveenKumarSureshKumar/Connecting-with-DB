# Connecting-with-DB
Install in SQL and connecting with DB


sudo apt update
sudo apt upgrade
sudo apt install mysql-client
mysql --version
or 
https://phoenixnap.com/kb/install-mysql-ubuntu-20-04 

Step 3 Connect with endpoint  
mysql -h <endpoint>  -u admin -p 

mysql -h database-2.cjkz84i4bp0t.ap-south-1.rds.amazonaws.com  -u admin -pcLi2eAJdEMmUoRFlAmvh

SQL 

create database firstdb;
 
SHOW DATABASES;    -- display databases 

create database naveen;

use naveen;

create table tutorials_tbl(
   tutorial_id INT NOT NULL AUTO_INCREMENT,
   tutorial_title VARCHAR(100) NOT NULL,
   tutorial_author VARCHAR(40) NOT NULL,
   submission_date DATE,
   PRIMARY KEY ( tutorial_id )
);

SHOW TABLES;

DROP TABLE tutorials_tbl ;

https://www.tutorialspoint.com/mysql/index.htm  
