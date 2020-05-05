## Latent Dirichlet Allocation

Latent Dirichlet Allocation (LDA) is a process used to generate a list of topics from a text corpus. To use LDA, the user must specify the number of topics they are initially looking for. LDA will infer what topic each word belongs to based on that word's appearance near other related words throughout the documents. The model relies on probability to determine whether a word belongs in one topic or another, and concocts a probability distribution relating the percentage of each topic reflected in each document. In this exercise, we'll use LDA to find topic trends among a large corpus of text.

![The leading voice in music journalism](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/20.png)

I chose to use a Kaggle [dataset](https://www.kaggle.com/nolanbconaway/pitchfork-data) containing 18 years worth of Pitchfork music reviews. The dataset exists as a `.sqlite` file with multiple tables, so my first task was extracting the columns I needed and outputing a `.csv` to work with. I found  instructions for doing so [here](https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-export-csv/).

![Make it a csv, today.](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/01.png)

Now I've got a table with two columns: one containing the genre of music being reviewed, and another the text contents of the review. We'll be performing LDA on the text contents.

![Spread them sheets](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/02.png)

Before performing any analysis on this corpus of text, we'll need to clean the data. By removing punctuation, making all words lowercase, removing stopwords, and stemming each word, we'll concentrate the information within each review and get stronger insights.

![Splish splash](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/03.png)

These lines will prepare the csv for reading and put it into a dataframe. The stopwords are augmented to include more common words that won't be useful for our processing. In this exercise we'll utilize the Porter Stemming algorithm, though I would be interested in seeing if lemmatization offers more comprehensive results.

Since the dataset is quite large, I'll time from the beginning of tokenization to the end.

![Stop those words](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/04.png)

Now we'll use the cleaned, tokenized words to create bags-of-words based on topic. We'll create a tokenized corpus for LDA to comb through and look for associative trends.

![Bag em up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/05.png)

I adjusted the preset arguments the following way: first, I stipulated that every word must be present in at least two of the reviews. Then I threw out each word that appeared in over three-fourths of all reviews. Further experimentation should see these two values fine tuned even more.

![Let's get familiar](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/06.png)

The above code combs through our dictionary and looks for trends. LDA requires knowing how many topics to find before it begins searching, so here I have chosen five. You can also specify the number of passes to make, though too many passes will result in an overfit model.

My dataset took a little over three minutes to fully tokenize. Here's the output after tokenization was complete:

![Tokenization, complete](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/08.png)

You can already see some important words, such as "eventually", "became" and "Minneapolis" are getting stemmed. When performing knowledge extraction, I much prefer to work with lemmatization, though this requires the addition of a pretrained language model to reduce words to their basic tense.

![Juju on that beat](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/09.png)

Here are the five topics created through LDA. It appears that Topic 0 gathers all words pertaining to hip hop, while Topic 2 pertains to EDM.

![Review zero](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/10.png)

When compared to each of the topics, the first review in our dataset shares 27% similarity with Topic 1, followed by 24% similarity with Topic 0, and less for the remaining three topics.

![Get it](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/11.png)

Now for some visuals. Using pyLDAvis, we can observe the most prominent words within each topic. We can also visualize how distinct each topic is from the others.

![Intertopic Distance Map](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/12.png)

<initial bar graph goes here>

These bubbles represent the distinct topics created by LDA. Well, their distinction may be suspect... take a look at topics 2 and 3 - they basically overlap! Topics 4 and 5 are clearly separate. We can click on each topic bubble to look closer at their words.

![I have the best words](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/13.png)

Here are the most prevalent words in all of the reviews, after passing through the filtering process.

![Check it](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/14.png)

Topic 5 appears to be hip hop based.

![200 BPM](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/15.png)

Topic 3 contains words related to electronic music.

![Blisters, fingers, etc.](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/16.png)

Topic 2 relates to instruments used to create rock music.

![Swing it, man](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/17.png)

A glance at the word list for Topic 4 reveals terms relevant to jazz music. Check out "blue", "note" and "compilation" towards the bottom of the list.

I omitted the word list for Topic 1 because I forgot to take a screenshot of it. Its word list focused more on rock music terms, but was not very well defined from my perspective.

## Let's Mix It Up

![Let's group up](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/18.png)

This is the intertopic distance graph generated by the following settings: `no_below = 3`, `no_above=0.80`, `num_topics = 10` and `num_words = 6`. Eight of the ten topics converge heavily on the left side of the graph, while two topics, though small, remain distinct: Topic 9 contains words such as "wilso", "lennon", "brian", "yoko", "pepper", suggesting it has focused on references to the Beatles and the Beach Boys. Topic 10 contains the words "wolf", "politics", "parade", "beck".

![Gotta keep 'em separated](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/19.png)

Reducing the number of topics and words resulted in greater separation of topic bubbles. Here my parameters were `num_topics = 4`, `passes = 10` and `num_words = 3`. The goal here is to derive more disparate, concentrated topics. The topics themselves are similar to the ones derived in the first trial above.

![Separation anxiety](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/21.png)

I obtained the best topic separation by drastically reducing the `no_above` variable to 25%. I wasn't sure what would happen, but the results are striking.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/22.png)

This Topic 1 contains terms relevant to the people performing the music, the songwriters, or perhaps the people sang about in songs.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/23.png)

Topic 2 pertains to the instruments used to create music, primarily jazz.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/24.png)

Topic 3 is very interesting: check out all of those harsh words evoking punk, metal and grunge. Rock on.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP6/25.png)

Topic 4 revisits our host of EDM-themed words found in other topics above.

## Conclusion

This was a cool exercise once I got it up and running. The pyLDAvis library is incredibly effective at conveying the trends between words and the topic distribution among documents in the corpus. I'd like to further adjust the parameters for this code and see what other topics I can generate. Since I was pleased with the results after lowering `no_above`, I might try increasing the number of topics. I would guess that more, distinct topics would arise as a result.