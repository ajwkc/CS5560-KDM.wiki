In this tutorial, I will introduce two Python libraries, NLTK and StanfordCoreNLP, and explain how to use them for natural language processing.

Natural language processing (NLP) is the process by which computers deconstruct, parse and interpret text. Human languages are incredibly complex in both grammatical structure and vocabulary diversity. Luckily, many tools exist to tokenize written phrases, identify the parts of speech, and parse sentences into a format that computers can understand. We will use some of these tools today to perform basic NLP operations on sample text.

First we'll create a new project in PyCharm, the Python IDE I'll be using for this course. I'm going to create a new project named ICP-2 in my CS5560 repo. I'm also going to create a virtual environment in which I can install all the Python libraries I'll be using for this course. Future projects will use this virtual environment, rather than using their own.

To enter the virtual environment, I have to activate it manually with the command `source ../venv/bin/activate`. Now any packages I install using `pip` will exist only in this isolated environment. Using `pip` I'll install  `nltk`.

## NLTK, spaCy & neuralcoref

With NLTK installed, I want to download all of the data I'll need. Entering the Python shell, I'll `import nltk` and access the downloader with `nltk.download()`. From there I can set the data directory to my repository for this class, and then download all of the sample texts and modules I'll need.

Now I'm ready to write some code. I'll create a new Python file named `icp2.py`. In the first few lines I'm importing NLTK and declaring two sample sentences I'll use for analysis. The `nltk.word_tokenize()` function breaks up the sentence into its word components, while `nltk.pos_tag()` associates each word with its correct part of speech. [Here](https://www.ling.upenn.edu/courses/Fall_2003/ling001/penn_treebank_pos.html) is a table that decodes the labels.

It is imperative to extract all important facts from text, including names, locations, measurements and events. These chunks are known as _named entities_ and may be extracted using NLTK. The function `nltk.chunk.ne_chunk()` will extract and label such entities for us.

Pronouns are frequently used in English to reference a person, place or thing previously mentioned or yet to be mentioned. To a computer, it is not immediately obvious what a specific pronoun refers to. I found another NLP library for Python, `called spaCy`, and a co-referencing resolution system trained on a neural network called `neuralcoref`. These two libraries in conjunction can indicate what object a pronoun is "pointing" to.

To set them up, I had to download `spacy==2.1.3`, which is an older version of the library, but the latest one compatible with `neuralcoref`. I also had to download the model for English with `spacy download en`.

In this example, I've created a third sample sentence that uses pronouns. In the code that follows, I load the English model for parsing, add it to the co-referencing pipeline, and print the results.

Here is my code's output using the NLTK, spaCy & neuralcoref modules.

## StanfordCoreNLP

A few more steps are necessary before we start using StanfordCoreNLP. We'll use `pip install stanfordcorenlp` to download the library, and then we'll have to download the API from [here](http://stanfordnlp.github.io/CoreNLP/api.html). This API will help us implement all the text processing we're about to do. I downloaded and extracted it into my ICP-2 project folder, as well as the JAR specifically for the English language.

I also had to install Java onto my machine, which did not come with it by default. I used the steps found [here](https://thishosting.rocks/install-java-ubuntu/) to do so. StanfordCoreNLP uses the API to do all of its communication. I navigated to the location where I unzipped everything, and booted up a local Java server with this command:

`java -mx4g -cp "*" edu.stanford.nlp.pipeline.StanfordCoreNLPServer -port 9000 -timeout  15000`

The Python code serves as a wrapper to communicate with the Java server. The Python commands are similar to those used with NLTK:

This is the output for the code above. StanfordCoreNLP performs all of the same commands as NLTK, in addition to co-reference resolution.