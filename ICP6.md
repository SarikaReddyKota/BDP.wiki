# **BIGDATA PROGRAMMING**

## **INTRODUCTION:**

Apache Solr and Apache Lucene.

## **SOFTWARE REQUIRED:**
 
 Cloudera; Github

## **IMPLEMENTATION:**

**QUESTION 1:**

i) First create the schema configuration using the below command

solrctl instancedir --generate /tmp/music1

ii) Then edit the schema configuration according to the data set.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/schema_music1.PNG)

iii)Now create Instance directory using below command

solrctl instancedir --create music1 /tmp/music1

iv) Then create the collection inside the instance directory

solrctl collection --create music1

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/music1_collection.PNG)

v) Then go to solr interface and then click on document now copy music dataset data and click on submit document.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/submitting_doc.PNG)

Performing the following queries on Music dataset:

**Keyword matching:**

Here we are looking for "Brian" keyword, as we are using keyword matching it only gives data that exactly contains "Brain"

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/music1_keyword.PNG)

**Wildcard matching:**

Here also we are looking for "Brian" keyword, using wildcard matching gives data if it contains contains "Brian" i.e, It gives all the data containing the parameter searched.

We can say that Keyword matching is the subset of wildcard matching.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/music1_wildcard.PNG)

**Range searches:**

It gives all the data that is in range specified. range can be performed on Numeric and date fields

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/range_music1.PNG)

**Boost:**
 
Boost gives priority to the parameters that has a boosting factor. The boosting factor taken can be 1.5, 2, 3, etc... Here boosting factor taken is 1.5

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/boost_music1.PNG)

**Fuzzy logic:**

It gives the data that has a nearly or approximate value which is mentioned in the query parameter.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/fuzzy_music1.PNG)


**QUESTION 2:**

i) First create the schema configuration using the below command

solrctl instancedir --generate /tmp/book10

ii) Then edit the schema configuration according to the data set.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/schema_book10.PNG)

iii)Now create Instance directory using below command

solrctl instancedir --create book10 /tmp/book10

iv) Then create the collection inside the instance directory

solrctl collection --create book10

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/book10_collection.PNG)

Performing below queries on Book data set:

**Proximity:**

It gives the data mentioned in the query has the keywords within the proximity factor provided.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/Proximity_book10.PNG)

**Keyword matching:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/keyword_book10.PNG)

**Range search:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/book10_range.PNG)

**Fuzzy Logic:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/fuzy_book10.PNG)

**Using AND:**

To search two different values using “and” operation at a time.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/book10_and%20query.PNG)

**Sort:**

Sorting using genre_s as the search parameter with the bookprice.

In q field-- genre_s: "fantasy" and in the sort field-- bookprice desc 

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP6/Screenshots/sort_book10.PNG)







 
 