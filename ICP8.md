# **BIGDATA PROGRAMMING**

## **INTRODUCTION:**

 Word Count and Secondary sort using scala and Apache spark.

## **SOFTWARE REQUIRED:**

Intellij with scala; Spark; Github

## **IMPLEMENTATION:**

i) First, Create a new project in intellij and select scala and sbt

ii)Create a new package inside the scala folder 

iii)Now create a new scala class to execute the codes given.

iv)Add the dependencies inside the build.sbt folder

libraryDependencies ++= Seq(

"org.apache.spark" %% "spark-core" % "2.1.0",

"org.apache.spark" %% "spark-sql" % "2.1.0" )

iv) Add run configuration with main class as packagename.objectname and set the program arguments as input output and select the default jdk.

### **QUESTION 1:**

Word count program with implementation of two actions and two transformations.

i)First create input folder and give the input.

ii)The code consists three actions named "map" and "flatMap" and "Reduce".

iii)The input will be splitted into lines and later these lines in to words using flat map and each word is mapped with a 1 with the help of the map function which later undergoes reduction to key value pairs of wordcount.

iv)This code also consists of two actions namely flatmap and Map and two transformations called count() and top().

v)The count() function is used to calculate the number of words in the input and the top() function is used to display the top words after flat map in the file.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/top.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/count.PNG)

**Map Phase Output:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/out2.PNG)

**Reduce phase Output:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/final_output.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/out1.PNG)


### **QUESTION 2:**

**Secondary sort:**

i)Firstly all the input values are considered as k0,k1,k2,k3 and then map the inputs as "(k0-k1,k2)"

ii)First split the input dataset with ',' and frame it as a required format using map function.

iii)Now using groupByKey and map values with the temperature and convert it into array then sort it.

iv)Use hash HashPartitioner as 1 so match the output.

**INPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempinput.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempout1.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempout2.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/Sort_output.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=BZ_oA9HPvyY