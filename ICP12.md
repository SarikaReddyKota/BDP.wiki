# **BIG DATA PROGRAMMING**

## **INTRODUCTION:**

Graph Frames and GraphX

## **SOFTWARES REQUIRED:**

Intellij with scala;

spark;

Github

## **IMPLEMENTATION:**

1. Create the project.

2. Add the dependencies for graphframes in the build.sbt file.

### **1. Import the dataset as a csv file and create data framesdirectly on importthan create graph out of the data frame created.**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q1C.PNG)

In this, the stations.csv and trips.csv files are imported and dataframes are created and printed the schema as below.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/2.PNG)

### **2. Concatenate chunks into list & convert to DataFrame**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q2C.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/3.PNG)

### **3.Remove duplicates and 4.Name Columns**

To remove the duplicates we are using the distinct on the id column on the station dataset. The distinct function takes only the unique records from the dataframe based on the key id.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q3C.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/4.PNG)

And also here the column 'name' of the station data is renamed to 'id' and the columns of 'start station' and 'end station' is renamed into 'src' and 'dest' from the trip table.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/5.PNG)

### **5.Output DataFrame**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q5C.PNG)

The dataframes of stations and trips are printed below.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/6.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/7.PNG)

### **6.Create vertices and 7.Show some vertices and 8.Show some edges**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q678C.PNG)

Here the vertices are created from the station dataset and edges from the trips dataset as below.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/8.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/9.PNG)

### **9.Vertex in-Degree and 10.Vertex out-Degree**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q910C.PNG)

Here we are getting the in and out degrees and we are ordering them by descending order and limiting it to 5 values.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/10.PNG)

### **11.Apply the motif findings**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q11C.PNG)

In this code we are finding the motif as we are writing the pattern for the subgraph we haven taken as the product of a goes to product and vice versa. We are displaying the possibilities here.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/11.PNG)

### **12.Apply Stateful Queries.**

This code is to find the motif by carrying state along the path.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q12C.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/15.PNG)

### **13. Subgraphs with a condition.**

This is the code to retrieve all the data which has trip duration greater than 600.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Q13C.PNG)

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/16.PNG)

###  **BONUS QUESTIONs:**

**1.Vertex degree**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Bous1c.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/12.PNG)

**2.common destinations in the dataset from location to location**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Bonus2c.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/13.PNG)

**3.HIGH IN DEGREE AND FEW OUT DEGREE:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Bonus45c.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/14.PNG)

**4.Save graphs generated to a file.**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP12/Outputs/Bonus5Output.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=JRuVPFhlPbs

