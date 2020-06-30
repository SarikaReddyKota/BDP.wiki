# **BIG DATA PROGRAMMING**

## **Introduction:**

Install and perform queries on Cassandra.

## **Software Required:**

Python2; Cassandra; Github

## **Implementation:**

i) First create a key space with the name "test" using below command:

CREATE KEYSPACE test WITH REPLICATION={'class':'SimpleStrategy','replication_factor':3}

In this simple strategy is used when we use simple datasets and Replication factor to make it fault tolerant.

ii) Then execute the below command to enter into the test key space using below command:

use test;

iii) Now create a table called "emp1" using below command:

create table emp1(employee_id int primary key,department text,lastname text,years_with_company int,hiredate date,jobtitle text,salary int,managerid int);

iv) Now load the csv file data into the emp1 table using below command:

copy emp1 (employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) from 'C:\Users\sarik\Downloads\employee_entries (1).csv' with delimiter='|' and HEADER=true;


![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/Keyspace_Table_creation.PNG)


v) Check whether the data from csv has been loaded to the table.

select * from emp1;

## **Question 1:**

**List the empID,ename,jobtitle,and hiredate of employee from the employee table.**

select * from emp1;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/question_1.PNG)

## **Question 2:**

**List the name,salary of the employees who are clerks.**

The CSV file doesnot contain clerks as jobtitle so insert a column having clerks as job title using below command:

Insert into test.emp1(employee_id,department,lastname,years_with_company,hiredate,jobtitle,salary,managerid) values (9,'Engineering','peter',4,'2004-02-22','clerks',5600,2);

Now list the name and salary of the employee whose job title is clerks using the following command:

select lastname,salary from emp1 where jobtitle='clerks' allow filtering;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/question_2_2.PNG)

## **Question 3:**

**List the name,job,salary of every employee joined on ‘february18,2000’**

select lastname,jobtitle,salary from emp1 where hiredate= '2000-02-18' allow filtering;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/question_3.PNG)

## **Question 4:**

**List name and annual salary of all the employees.**

select lastname,salary from emp1;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/question_4.PNG)

## **Question 5:**

**Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.**

select lastname,salary,managerid from emp1 where salary=45000 allow filtering;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/question_5.PNG)

## **BONUS:**

i) First create a custom index for the column lastname in the table emp1 using below command:

CREATE CUSTOM INDEX lastname_idx ON emp1 (lastname) USING 'org.apache.cassandra.index.sasi.SASIIndex' WITH OPTIONS = {'mode': 'CONTAINS', 'analyzer_class': 'org.apache.cassandra.index.sasi.analyzer.StandardAnalyzer', 'case_sensitive': 'false'};

As lastname is not the primary key so we are creating custom index to access the emp1 table using lastname.

ii)Now enable  the value of enable_user_defined_function and scripted user defined function to true in cassandra.yaml file in conf folder


## 1. Query that displays last names with first letter capitalized and all other letters in lowercase 

CREATE FUNCTION IF NOT EXISTS capitalfirstletter (column TEXT)
        ... RETURNS NULL ON NULL INPUT
        ... RETURNS text
        ... LANGUAGE javascript AS
        ... $$ column.charAt(0).toUpperCase() + column.slice(1) $$;

Now display the data by:

select capitalfirstletter(lastname) from emp1;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/capital_commands.PNG)
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/bonus_capital.PNG)

## ** 2.Query to find length of lastnames whose lastnames start with J, G or S.**

i) create a user defined function called len using below command:

CREATE FUNCTION IF NOT EXISTS len (input text) CALLED ON NULL INPUT RETURNS int LANGUAGE java AS 'return input.length();';

Displays the lastnames starts with 'G' using the below command:

select lastname from emp1 where lastname like 'G%';

Displays the length of name starts with “G” using the below command:

select len(lastname) from emp1 where lastname like 'G%';

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP7/screenshots/bonus_output.PNG)


