# **BIG DATA PROGRAMMING**

## **INTRODUCTION:**
Use of Sqoop to import and export between HDFS and RDBMS.

## **SOFTWARE REQUIRED:**
Cloudera; sqoop

## **IMPLEMENTATION:**

i) Installed sqoop using commands provided.

**Question 1:**

 Use Sqoop to import and export mySQL Tables to HDFS.

i)Start the MySQL service with the below command

sudo service mysqld start

ii)Enter MySQL shell by using following command

mysql -u root - pcloudera

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/entering_sql.PNG)

iii)Create a new databasename icp5 in mysql using the below command

create database icp5;

iv)Now to create a table in icp5 database we need to use the same database using the below command

use icp5;

v) Now create a table called "student" with two columns "st_id" and "st_name" and st_id as primary key using below command

create table student(st_id INT NOT NULL AUTO_INCREMENT, st_name varchar(10), primary key(st_id));

vi) Now insert values in the newly created table sample using below commands

insert into student values(10, 'sarika'), (20, 'shruthi), (30, 'swetha');

vii)To check whether values have been inserted properly use select command as follows

select * from student;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/tablecreation.PNG)

viii)exit from mysql using below command

exit;

ix)Now to import student table data to HDFS, using the below command

sqoop import --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table student;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/import_command.PNG)

x) Listing HDFS using the following commands:
$ hadoop fs -ls student/

$ hadoop fs -cat student/
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/1_import_hadoop_ls.PNG)

OUTPUT:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/import_total_output.PNG)
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/importoutput_1.PNG)

xi)To export data from HDFS, using  the same data which has been imported to hdfs from SQL, create a new table called "studsurvey" in mysql 
create table studsurvey(id int, name varchar(10));

xii) Now using port command we can export data from hdfs to the mysql table "studsurvey" using command below:

sqoop export --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table studsurvey --export-dir /user/cloudera/student/part-m-00000

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/1_Export_command.PNG)

xiii) Now for the output give following command
select * from studsurvey;
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/1_Export_output.PNG)

**Question 2:**

Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases:

Importing from mysql to HIVEDB

i)First create a table as below in sql
create table studentmain(s_id int NOT NULL , name varchar(100),primary key(st_id)) ; 

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_table_creation_import.PNG)

ii) Insert values into the table

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_insert_table.PNG)

iii) Now import using the below command from sql to hive:

sqoop import --connect jdbc:mysql://localhost/icp5db --username root --password cloudera --table studentmain --hive-import --create-hive-table --hive-table default.students1;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_import_hive%20command.PNG)

Hue visualised ouput is:

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_hive_import_output.PNG)

iv) Enter into mysql and create table called "moviesnew" using below command

create table moviesnew(id int, title varchar(100), genre varchar(100))

v)Now export movies.csv from HDFS to SQL using below command

sqoop export --connect jdbc:mysql://localhost/icp5 --username root --password cloudera --table moviesnew --export-dir /user/hive/warehouse/movies/movies.csv
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_hive_export%20command.PNG)

vi) Output can be seen by giving
select * from moviesnew;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/2_export_sql_output.PNG)

**Question 3:**

Perform word count; Statistics and pattern identification on hive table:

i)To run word count on movies table in hive,
concat columns with ',' separated then so the word count by splitting the file with ',' separated. see the below command

CREATE TABLE word_count_movies_updated AS SELECT word, count(1) AS count FROM (SELECT explode(split(concat_ws(',',cast(id as string),title,genre),',')) AS word FROM moviesnew) w GROUP BY word ORDER BY word; 

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/3_wordcount_output.PNG)

Hue visualised output is:

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/3_wordcount_out.PNG)

ii) To get the statistics of a hive table, run the below command

analyze table moviesnew compute statistics;

Output is:

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/3_statistics_output.PNG)

iii)For identifying pattern run the below command

select title from moviesnew where title like '%1995%'

Output is:

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP5/queries%20and%20Outputs/3_pattern_output.PNG)





