## Term Frequency & Inverse Document Frequency
Term frequency / inverse document frequency is a measure for how important a term is within a corpus of text. _Term frequency_ refers to the prevalence of a given word within a document, while _document frequency_ refers to how often that word appears in a document within an entire corpus of texts. The two are used in tandem to determine how relevant a word is within a corpus. In essence, the TF-IDF weight of a word increases with its appearance in an individual document, and decreases with its prevalence across all documents. Search engines may use TF-IDF scores to determine the discriminant words in a series of documents.

### Task 1
The first problem of this assignment uses Spark to read five pieces of text into a dataframe. The texts are abstract summaries from five academic journals obtained from EBSCOhost using the search terms "physics" and "consciousness". Please see `abstracts_cited` for complete citations of these texts.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/01.png)

The start of the code simply initiates the Spark session and creates a dataframe named `abstracts`. Spark iterates through all five text files, delineating at the line breaks, and adding each line to its own individual row. Since the text files have no headers, Spark assigns a default schema with column name "value" to the table. Next, the rows are tokenized, the topic frequencies of 20 features are measured, then scaled for inverse document frequency, and finally passed to the end table.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/02.png)

Here is a screenshot of the output table. Truncating is disabled so that the full row sizes may be seen. Each row begins with 20, an indication of the number of possible features that appear in each line, followed by the TF-IDF scores for each feature.

### Task 2
The second task is similar to the above task, but instead of scoring individual words, we will instead score _phrases of words_ as they occur in the texts. This means we are taking an n-gram approach and assuming that the words' importance is somewhat determined by their neighboring words.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/03.png)

The only significant change from before is that now we're combining the words into groups of length _n_. I decided to use a bundle size of five words per gram and see how the results turned out. I also increased the number of extractable features to 40.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/04.png)

## Task 3
Now we'll mess around with vector representations of words. For this task, we'll convert our word scores to vectors, whose dimensional cardinality equals the number of features extracted for each word.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/05.png)

After reading the files and tokenizing, we'll pass the tokenized words through the `word2Vec` function, and create a model with our vectors. Now, when we input a word (say, "quantum"), we'll retrieve a list of synonymous words contained within our corpus of journal abstracts.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/06.png)

## Task 4
Finally we'll attempt to vectorize our words in n-gram groups. I'll shorten the n-gram length from five to three, in order to maintain some of the adjacent connectivity the words have with one another.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/07.png)

Here I am again grouping the words into n-grams of size 3, and then passsing the n-grams themselves into the vectorizor! The result is a richer model that takes a further look at the context of each word, then rendering its extracted features into a measurable and comparable vector.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP5/08.png)

These are the synonyms for the query "science". Looks pretty good to me! Lots of sciencey words we've got there, yup.

# Conclusion
Context is everything. When we're considering the meaning and importance of a word, we must look at several levels: first, at the word's immediate and nearest word neighbors, at the individual documents it appears in, and at its presence on a document scale within our corpus. TF-IDF and word vectorization allow users to obtain rich information about a topic's presence and weighted relevance.