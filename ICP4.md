# **BIGDATA PROGRAMMING**

## **Introduction:**
Creating tables and executing basic queries using Hive.

## **Softwares Required:**
cloudera; Github

## **Implementation:**
1) Firstly, Enter into Hive by using command hive.
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/hive.PNG)

## **PART-1:**
* Now create a table called petrol using the below command:
create table petrol (distributer_idSTRING,distributer_nameSTRING,amt_INSTRING,amy_OUTSTRING,vol_ININT,vol_OUTINT,yearINT) row format delimited fields terminated by ‘,’ stored as textfile;

* Load the petrol.txt into the newly created table petrol using following command:
load data local inpath ‘/home/cloudera/Downloads/petrol.txt’ into table petrol;

Check whether the data has been loaded into table using below command:
select * from petrol;
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/Select.PNG)

1)In real life what is the total amount  of petrol in volume  sold by every distributor?
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/totalamount_1_1.PNG)

2)Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?
Using ORDER BY:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/Top10distri_1_2.PNG)

3)Find real life 10 distributor name who sold petrol in the least amount.

Using **Order BY**:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/leastdistributor_1_3.PNG)

using **CLUSTER BY**:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/clusterby_task1_3.PNG)

using **DISTRIBUTE BY**:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/distributeby.PNG)

Using **SORT BY**:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/sortby_task1_3.PNG)

4)List all distributors who have this difference, along with the year and the difference which they have in that year:

select distributer_id,year,(vol_IN-vol_OUT) as difference from petrol where (vol_IN-vol_OUT)>500;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/difference_1_4.PNG)

## **PART-2:**
Now create a table called Olyampics using the below command
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/olyampictable_creation.PNG)

1)Using the dataset list the total number of medals won by each country in swimming:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/totalmedals_2_1.PNG)

2)Display real life number of medals India won year wise:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/year_2_2.PNG)

3)Find the total number of medals each country won display the name along with total medals:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/totalmedalswithnameofcountry_2_3.PNG)

4)Find the real life number of gold medals each country won:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/eachcountry_2_4.PNG)

5)Which country got medals for Shooting, year wise classification?

Run the below query:

select * from olympicnew where sport='Shooting' order by country group by year;
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/shooting_2_5.PNG)

 ## **PART3:**

1)Now create 3 tables Movies, ratings, users and Load the movies.csv, ratings.csv and users.csv into the newly created tables:
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/moviestable.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/ratingstable.PNG)

![[](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/userstable_load.PNG)

2)For movies table:–List all movies with genre of movie is “Action” and “Drama”:

Run the below query:

select * from moviesnew where genre like '%Drama%' and genre like '%Action%';

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/moviesaction_3_1.PNG)

3)For Ratings table:–List movie ids of all movies with rating equal to 5:

Run the below query to get movies with ratings equal to 5:

select m.id,r.rating from moviesnew m join ratings r on (m.id=r.id) where r.rating = 5.0;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/movies_3_3.png)
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/movies_3_3_2.PNG)

4)Find top 11 average rated "Action" movies with descending order of rating.

Run the below query:

select m.title,avg(r.rating) as x from moviesnew m join ratings r on (m.id=r.id) where m.genre like '%Action%' group by m.title order by x desc limit 11;

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/5%20avg%20rated%20action%20movies-3-4.PNG)
![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP4/output_screenshots/Movie_3_4_2.PNG)





