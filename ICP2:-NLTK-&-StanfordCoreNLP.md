In this tutorial, I will introduce two Python libraries, NLTK and StanfordCoreNLP, and explain how to use them for natural language processing.

Natural language processing (NLP) is the process by which computers deconstruct, parse and interpret text. Human languages are incredibly complex in both grammatical structure and vocabulary diversity. Luckily, many tools exist to tokenize written phrases, identify the parts of speech, and parse sentences into a format that computers can understand. We will use some of these tools today to perform basic NLP operations on sample text.

![Welcome to PyCharm](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/01.png)

First we'll create a new project in PyCharm, the Python IDE I'll be using for this course. I'm going to create a new project named ICP-2 in my CS5560 repo. I'm also going to create a virtual environment in which I can install all the Python libraries I'll be using for this course. Future projects will use this virtual environment, rather than using their own.

![PyCharm Deux](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/02.png)

To enter the virtual environment, I have to activate it manually with the command `source ../venv/bin/activate`. Now any packages I install using `pip` will exist only in this isolated environment. Using `pip` I'll install  `nltk` and, later, `stanfordcorenlp`.

![Virtual, man](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/03.png)

## NLTK, spaCy & neuralcoref

With NLTK installed, I want to download all of the data I'll need. Entering the Python shell, I'll `import nltk` and access the downloader with `nltk.download()`. From there I can set the data directory to my repository for this class, and then download all of the sample texts and modules I'll need.

![Time to download](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/05.png)

Now I'm ready to write some code. I'll create a new Python file named `icp2.py`. In the first few lines I'm importing NLTK and declaring two sample sentences I'll use for analysis.

![Dog and bear meet Python](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/06.png)

The `nltk.word_tokenize()` function breaks up the sentence into its word components, while `nltk.pos_tag()` associates each word with its correct part of speech. [Here](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) is a table that decodes the labels.

![Token it up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/07.png)

It is imperative to extract all important facts from text, including names, locations, measurements and events. These chunks are known as _named entities_ and may be extracted using NLTK. The function `nltk.chunk.ne_chunk()` will extract and label such entities for us.

![Albacore chunk lite](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/08.png)

Pronouns are frequently used in English to reference a person, place or thing previously mentioned or yet to be mentioned. To a computer, it is not immediately obvious what a specific pronoun refers to. I found another NLP library for Python, `called spaCy`, and a co-referencing resolution system trained on a neural network called `neuralcoref`. These two libraries in conjunction can indicate what object a pronoun is "pointing" to.

To set them up, I had to download `spacy==2.1.3`, which is an older version of the library, but the latest one compatible with `neuralcoref`. I also had to download the model for English with `spacy download en`.

![More sentences about canines and food](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/09.png)

In this example, I've created a third sample sentence that uses pronouns. In the code that follows, I load the English model for parsing, add it to the co-referencing pipeline, and print the results.

Here is my code's output using the NLTK, spaCy & neuralcoref modules.

![All put out](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/10.png)

## StanfordCoreNLP

A few more steps are necessary before we start using StanfordCoreNLP. We'll use `pip install stanfordcorenlp` to download the library, and then we'll have to download the API from [here](http://stanfordnlp.github.io/CoreNLP/api.html). This API will help us implement all the text processing we're about to do. I downloaded and extracted it into my ICP-2 project folder, as well as the JAR specifically for the English language.

I also had to install Java onto my machine, which did not come with it by default. I used the steps found [here](https://thishosting.rocks/install-java-ubuntu/) to do so. StanfordCoreNLP uses the API to do all of its communication. I navigated to the location where I unzipped everything, and booted up a local Java server with this command:

`java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout 15000`

![Will you let me be your server](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/12.png)

The Python code serves as a wrapper to communicate with the Java server. The Python commands are similar to those used with NLTK:

![It wasn't tuna, that's why](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/13.png)

This is the output for the code above. StanfordCoreNLP performs all of the same commands as NLTK, in addition to co-reference resolution.

![Analyze this](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/11.png)

The last neat thing we'll do with text today is use sentiment analysis to determine whether a sentence is positive, negative or neutral in tone. While these labels are somewhat dubious, they are interesting to see in action. Sentiment analysis works by first assigning words and phrases with a positive or negative score, and then assessing a sentence's attitude based on its individual scores.

Instead of hardcoding a string to be analyzed, I found the first few paragraphs of Henry David Thoreau's _Walden_ and saved them into a text file. Using Python we can open the file and parse through sentence by sentence.

One final and frustrating detail: StanfordCoreNLP's native Python wrapper does not support sentiment analysis. I found another wrapper (the similarly named `pycorenlp`) and setup the sentiment analyzer. Much thanks to Usman Malik for his [helpful tutorial](https://stackabuse.com/python-for-nlp-getting-started-with-the-stanfordcorenlp-library/) on both setting up and printing the results.

![Green beans](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/14.png)

![Positively transcendental, man](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP2/16.png)