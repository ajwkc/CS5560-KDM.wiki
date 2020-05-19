In this exercise we will utilize more features with both NLTK and StanfordCoreNLP. Given an input word, we will be able to produce its definition, a list of synonyms, antonyms and other related words. We will also extract the preticate-subject-object triplet from a sentence, a task of vital importance when a computer deciphers the meaning of written text.

![Important imports](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/01.png)

We will again import the NLTK and StanfordCoreNLP modules into our code. Specifically, we are using NLTK's WordNet interface, which links individual words by their relationship, whether similar or opposite in meaning.

![Server up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/02.png)

Here we again configure the Java server needed to communicate with StanfordCoreNLP. Just like in ICP-2, our sample sentence is annotated with various tags that our machines can understand. Notice the included annotation for OpenIE, which will distill our sentence down to its triplet form.

![Spit it out](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/03.png)

After the text is annotated we need to view the relevant information. You'll notice below that _two_ triplets are extracted: the basic **eat(Bill, vanilla ice cream)** and the more detailed **eat vanilla ice cream with(Bill, chocolate chips)**.

![They call me the dictionary](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/05.png)

Now we will use WordNet to retrieve any words related to our word of choice. For example, using the word 'window' as input, we can get its definition, its synonyms, antonyms, homonyms and more. 

![They call me the dictionary](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/08.png)

The last thing we'll do in this lesson is extract a verb's entailments, or the precursory verbs that are implied.By appending the `entailments()` method to our word, we'll get a set of verbs that precede our verb of choice. I've chosen the word 'breathe', which implies that whoever is also 'inhaling' and 'exhaling'.

![They call me the dictionary](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP3/07.png)

Though this lesson merely expands on two libraries we've already utilized, we've added more tools to our NLP repertoire and are one step closer to harnessing a computer's ability to interpret written text.