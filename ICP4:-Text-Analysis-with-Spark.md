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

![Schemin'](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/07.png)

The command `printSchema()` displays the column attributes, inferred from the file's header.

![Show me the data](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/08.png)

`show(n)` displays the first _n_ entries in the RDD.

Spark can perform _transformations_ and _actions_ on RDDs. A transformation takes RDDs as input and produces a new RDD based on desired criteria. An action simply produces some calculation or result.

Say we wanted to identify all female customers in our dataset. We can create a new RDD by filtering out all records containing 'female' in their gender field. To do this we'll write `fCust = file.filter(file['gender'] == 'Female')`. Similarly, to filter out all senior citizens, we'll use `ssCust = file.filter(file['SeniorCitizen'] == '1')`

To determine all female senior citizens, we'll do the following:

![Middle of the Venn diagram](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/09.png)

The `intersect()` method treats the fCust and ssCust RDDs as sets and returns their intersection. We can assign the intersection its own RDD with `fssCust = fCust.intersect(ssCust)`.

Now we'll perform some actions without the need of new RDDs. To display the contract types in our original dataset:

![How long you in for?](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/11.png)

To display the number of customers with or without dependents:

![Getting those tax breaks](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/12.png)

Let's close with a more complex query. Say we want to calculate the average monthly rate that senior citizens pay by gender. To do this we'll use an aggregate function: first grouping our ssCust RDD by gender, then taking the mean of each gender's MonthlyCharge attribute. Here is the result:

![Important insights](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP4/13.png)

In this exercise we've covered the basics of using Spark to gain insights from text and CSV files. We implemented a simple word count, and then we found insights from a large data file using RDDs. Spark allows data scientists to retrieve information from large, distributed datasets that would normally take much longer on one single machine.