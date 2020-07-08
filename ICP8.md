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

i)The code consists three actions named "map" and "flatMap" and "Reduce"

ii)This code also consists of two transformations namely count() and top().

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/top.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/count.PNG)

**Map Phase Output:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/out2.PNG)

**Reduce phase Output:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/out1.PNG)

### **QUESTION 2:**

**Secondary sort:**

i)First split the input dataset with ',' and frame it as a required format using map function.

ii)Now using groupByKey and map values with the temperature and convert it into array then sort it.

iii)Use hash HashPartitioner as 1 so match the output.

**INPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempinput.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempout1.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP8/outputs/tempout2.PNG)



