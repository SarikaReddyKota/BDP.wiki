# **BIGDATA PROGRAMMING**

## **INTRODUCTION:**

Apache Spark Streaming

## **SOFTWARE REQUIRED:**

Pycharm;

Github

## **IMPLEMENTATION:**

## **QUESTION 1:**

## **1. Spark Streaming using log file generator.**

1. save the text file called lorem.txt to generate log files.

2. First create the log folder in the current path where the sourcecode is present.

3. Run the File.py to generate the log files.

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP11/Outputs/logs.PNG)

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP11/Outputs/log_folder.PNG)

3.Simultaneously run the streaming.py file which takes the generated log files and split the each line with delmiter space and then map with each word with 1 and uses the reduce by key to count the words.

Example:

hi this is sarika

the output at the mapper is hi

(hi,1) (this,1) (is,1) (sarika,1) (hi,1)

Then the output at the reducer is

(hi,2) (this,1) (is,1) (sarika,1)

So the output after streaming by taking random from logs:

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP11/Outputs/streaming.PNG)

## **QUESTION 2:**

## **Write a spark word count program of Spark Streaming received from a data server listening on a TCP socket.**

1.Install the netcat package from the link provided below and give nc as password while extracting.

2.Put all the files extracted into a folder and set the path of the folder in the path of the environment variable.

3.Now open the command prompt and type nc -l -p 8096

4.we can give port number of our choice and the same port number should be given in the code as well.

## **OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP11/Outputs/socket_streaming.PNG)

## **BONUS QUESTION:**

## **1.Spark Streaming for Character Frequency using TCP Socket:**

1. For the bonus question also stream the data from tcp socket created in the port 8096.

2. Now open the command prompt and provide the input.

3.Here the data that is given as the input in the command prompt is splitted into lines which will again be split into words seperated by space.

4.Now each word will be mapped with its length and the reducer groups each group of words with the same length and gives the output.

## **OUTPUT:**

![](https://github.com/SarikaReddyKota/BDP/blob/master/ICP11/Outputs/wordletterfrequency.PNG)

## **VIDEO LINK:**

https://www.youtube.com/watch?v=kBx_IHvRzKc






