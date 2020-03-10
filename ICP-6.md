I chose to use a Kaggle [dataset](https://www.kaggle.com/nolanbconaway/pitchfork-data) containing 18 years of Pitchfork music reviews. The dataset exists as a `.sqlite` file with multiple tables, so my first task was extracting the columns I needed and outputing a `.csv` to work with. I found  instructions for doing so [here](https://www.sqlitetutorial.net/sqlite-tutorial/sqlite-export-csv/).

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