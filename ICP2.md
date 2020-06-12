 **BIG DATA PROGRAMMING**
Name: Sarika Reddy Kota
Class Id: 20
Team Id:   6

  **1.Counting the frequency of words in the given input with MapReduce algorithm**

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordcount_code1.PNG)
![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordcount_code2.PNG)

Here is the command to run the exported jar file from Eclipse:

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordcount_1command.PNG)

Hue visualization:

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordcount_output.PNG)

  **2.Counting the frequency of words in given text file that starts with letter ‘a’ Use the text file as input.**

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordswithA_code1.PNG)
![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordswithA_code2.PNG)

Here is the command to run the jar file:

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordswithA_command.PNG)

Hue Visualization:

![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/wordswithA_output.PNG)

**Bonus Question**

Determine the prime number in input and print number only once:

1.The Input is loaded in to hdfs

2.Inside the Mapper function the each and every element is passed to the combiner.The combiner combines the inputs incase if it is repeated and the unique value of the key is passed to the reducer.

3.Inside the reducer for every number with help of simple math logic the number is identified whether the number is prime or not.
Here is the command to run the exported jar file from Eclipse:
![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/prime_command.PNG)

Hue visualised output is:
![](https://github.com/SarikaReddyKota/BDP/blob/master/bdp/ICP2/Screenshots/prime_outputN.PNG)

