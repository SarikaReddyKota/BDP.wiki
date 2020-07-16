# **BIGDATA PROGRAMMING**

## **INTRODUCTION:**

Data Frame and SQL

## **SOFTWARE REQUIRED:**

Pycharm;

pyspark;

Github

## **IMPLEMENTATION:**

## **PART 1**

## **QUESTION 1:**

**Import the dataset and create data frames directly on import.**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part1_question1.PNG)

## **QUESTION 2:**

**save data to file.**

Now Save data to the file 'Spark_survey1'.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part1_question2.PNG)

## **QUESTION 3:**

**Check for Duplicate records in the dataset.**

i)Now check for the duplicates in the dataset

ii)Then verification of duplicates whether present or not after dropping the duplicates.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part1_question3.PNG)

## **QUESTION 4:**

**Apply Union operation on the dataset and order the output by CountryName alphabetically.**

i)Creating two tables male table and female table based on gender and merging them using union operation

vii)Order the output by country.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part1_question4.PNG)

## **QUESTION 5:**

**Use Groupby Query based on treatment**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part1_question5.PNG)

## **PART 2**

## **QUESTION 1**

**Apply the basic queries related to Joins and aggregate functions (at least 2)**

**Join Query 1:**

Select the people both from the male and female tables joined by country

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m join Table_Female f on m.Country = f.Country"

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part2_question1_join.PNG)

**Aggregate Function**

Calculate the sum of ages of all the people in the dataframe

"select sum(Age),count(Gender) from Survey"

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part2_question1_Aggregate.PNG)

**Join Query 2:**

Selecting the people both from the male and female tables joined by state

"select m.age,m.Country,m.Gender, m.treatment,f.Gender,f.treatment from Table_Male m left join Table_Female f on m.State = f.State"

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part2_question1_join2.PNG)

## **QUESTION 2:**

**Write a query to fetch 13th Row in the dataset.**

Identifying the 13 rows of the dataframe using limit to 13 then displaying the first row data in reverse order.

Actual 13 th row in the csv file.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP10/Outputs/part2_question2.PNG)


## **VIDEO LINK**

https://www.youtube.com/watch?v=TouFDZa85DM

