Distributed computing is handy when a dataset's size pushes the limits or exceeds that of one single machine. Hadoop's Distributed File System can efficiently spread large datasets across multiple hosts, allowing for processing to be done in parallel. Spark, a suite of parallel-computing tools, can be used on top of an HDFS to compute results at fast speeds. In this lesson, the fundamentals of Spark are introduced in both text and CSV contexts.

![Let's start something new](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/01.png)

First I've created a new project named ICP4. For consistency I will use the same virtual environment I've used for the past projects in this course. In this environment I could easily `pip install pyspark`. However, I've already installed Spark on my computer for another class, so I will configure my project accordingly.

![The points DO matter](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/03.png)

Going to File > Settings > Project > Project Structure, we can add the path to my computer's Spark installation, specifically to its Python wrapper.

![Count 'em up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/04.png)

The prototypical introduction to Spark is a word count application. I've created a small text file named `index.txt`. The following code separates the words by spaces, assigning a value of 1 for each word, and then consolidating the word counts.

Here are the results from the word count:

![College left its mark on me](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/05.png)

Next we will use Spark to make some queries on a dataset of phone customers. Our file is `data.csv`, a toy dataset containing thousands of phone customer records. The table's attributes include customer gender, tenure, senior citizen status, monthly charges, etc. We can glean some insights from the dataset with some relatively simple Spark commands.

![Bolt 'em on](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/06.png)

The first line enables our use of SQLContext, allowing us to make SQL-like queries on our data. The second line pipes our data into an RDD, or a _resilient distributed dataset_. RDDs are immutable in order to be quickly read and counted.