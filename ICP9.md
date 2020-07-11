# **BIGDATA PROGRAMMING**

## **INTRODUCTION:**

Perform kmeans clustering algorithm ,merge sort and DFS using spark and scala.

## **SOFTWARE REQUIRED:**

Intellij; scala; Github

## **IMPLEMENTATION:**

### **QUESTION 1:**

**1.K-Means Clustering Algorithm**

Input is Crime dataset

i)Here the number of clusters are selected randomly which is the k value.

ii)The number of inputs range is also randomly selected.

iii)Cluster the data into into two classes using kmeans.

iv)Then classify the observations into clusters by calculating the mean square error.

v)Centroids of each cluster is calculated.

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP9/Outputs/Kmeans_output.png)

## **QUESTION 2:**

**2. Merge Sort Algorithm**

i)The mergeSort method takes the middle index number by dividing the input list length with 2.

ii)If the middle number is zero then it returns the same input list.

iii)If the middle number is not zero, it splits the the input list exactly at the middle number.

iv)After split, the input list will become two lists namely left,right and the mergeSort method will be again called with the two split lists and this this process goes on till the elements in array becomes one(recursive function).

v)After that, a method with the name "merge" will be called where it checks for the each number with the greater or lesser with other number and then merge into a single list.

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP9/Outputs/mergesort_output.png)

## **QUESTION 3:**

**3. DepthFirst Search**

i)Give input graph and a start vertex 1 to a method named DFS.

ii) In the DFS method, one more method will get called DFS0 with the start vertex 1 and the List visited(on the first call visited value will be null).

iii)In this method,it will check for the vertex visited and if it is visited it will get the next neighbor vertex which is not visited.

iv)The same DFS0 will be called(recursive function) for all the vertex and get the final list with all the values.

v)Finally the method output will be reversed which is the required output.

**OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP9/Outputs/DFS_OUtput.png)


##** VIDEO LINK:**

https://www.youtube.com/watch?v=e6uI47HF1nw
