In this exercise we will utilize more features with both NLTK and StanfordCoreNLP. Given an input word, we will be able to produce its definition, a list of synonyms, antonyms and other related words. We will also extract the preticate-subject-object triplet from a sentence, a task of vital importance when a computer deciphers the meaning of written text.

![Important imports](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/01.png)

We will again import the NLTK and StanfordCoreNLP modules into our code. Specifically, we are using NLTK's WordNet interface, which links individual words by their relationship, whether similar or opposite in meaning.

![Server up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/02.png)

Here we again configure the Java server needed to communicate with StanfordCoreNLP. Just like in ICP-2, our sample sentence is annotated with various tags that our machines can understand. Notice the included annotation for OpenIE, which will distill our sentence down to its triplet form.

![Spit it out](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/03.png)

After the text is annotated we need to view the relevant information. You'll notice below that _two_ triplets are extracted: the basic **eat(Bill, vanilla ice cream)** and the more detailed **eat vanilla ice cream with(Bill, chocolate chips)**.

![They call me the dictionary](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/04.png)