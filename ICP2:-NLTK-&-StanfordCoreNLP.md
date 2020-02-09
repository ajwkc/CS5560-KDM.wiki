In this tutorial, I will introduce two Python libraries, NLTK and StanfordCoreNLP, and explain how to use them for natural language processing.

Natural language processing (NLP) is the process by which computers deconstruct, parse and interpret text. Human languages are incredibly complex in both grammatical structure and vocabulary diversity. Luckily, many tools exist to tokenize written phrases, identify the parts of speech, and parse sentences into a format that computers can understand. We will use some of these tools today to perform basic NLP operations on sample text.

First we'll create a new project in PyCharm, the Python IDE I'll be using for this course. I'm going to create a new project named ICP-2 in my CS5560 repo. I'm also going to create a virtual environment in which I can install all the Python libraries I'll be using for this course. Future projects will use this virtual environment, rather than using their own.

To enter the virtual environment, I have to activate it manually with the command `source ../venv/bin/activate`. Now any packages I install using `pip` will exist only in this isolated environment. Using `pip` I'll install both `nltk` and `stanfordcorenlp`.

With NLTK installed, I want to download all of the data I'll need. Entering the Python shell, I'll `import nltk` and access the downloader with `nltk.download()`. From there I can set the data directory to my repository for this class, and then download all of the sample texts and modules I'll need.

Now I'm ready to write some code. I'll create a new Python file named `icp2.py`. In the first few lines I'm importing NLTK and declaring two sample sentences I'll use for analysis.

A few more steps are necessary before we start using StanfordCoreNLP. We'll have to download the API from [here](http://stanfordnlp.github.io/CoreNLP/api.html). This API will help us implement all the text processing we're about to do. I downloaded and extracted it into my ICP-2 project folder, as well as the JAR specifically for the English language.