# Sentiment Analysis for Movie Reviews
In this project we will use a sentiment analysis model to predict the overall tone of a movie review, and then check to see if our prediction is correct. The model will train on a dataset with 2000 movie reviews, tagged either positive or negative, and will attempt to learn the connections between vocabulary words that determine the tone of a review.

The sentiment model is likely to associate reviews that contain the words "horrible", "terrible", "disgusting" and "awful" as negative, reviews with "amazing", "incredible", "poignant" and "fantastic" as positive. But what about reviews written in more subtle language?

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/01.png)

When our sample code is ran as-is, these are the results. As you can see, the set of 2000 movie reviews is partitioned into two groups: one for training, and one for testing. The code initially allots 80% of the reviews for training.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/02.png)

The second part of the output uses a few brand new reviews to measure the model's accuracy. As shown, the model's confidence wavers between 60-80%. Not terrible, but definitely improvable.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/03.png)

The reviews are contained in separate 'positive' and 'negative' directories. When the model is training, it uses the text's origin to assign its label.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/04.png)

The first thing I did was lower the training set from 1600 to 1200, and noticed a slight overall accuracy from 73.3% to 76.6%. I would have expected the accuracy to decrease, since there are less reviews to train from, and fewer insights for the machine to learn.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/05.png)

Lowering the training set lower further improved our model's accuracy. I obtained the highest accuracy model with a 50/50 split between training and testing sets. If I had to offer an explanation, I would venture to guess that too large a training set spreads the model's awareness too thin, overloading it with word sentiments and relationships with the word's near neighbors. Too small a training set, however, is prone to overfitting the data and keeping valuable learning experience away from the model.

## Can We Fool The Model? Let's Find Out

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/06.png)

These are the initial 'reviews' used to test our model's classification skills. A bit on the nose, they seem. I've written some new ones in an attempt to put our model to the test.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/07.png)

The first two carry a positive sentiment, while the last two are negative. But can our model detect astonishment, bafflement, sarcasm or abject horror?

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP10/08.png)

Turns out, no, it cannot. Wrong on all accounts, especially the sarcastic third review. The model teeters on the fourth review, sitting at 50% confidence, but who likes a centrist? I wonder if punctuation in each review plays an influence in their classification, implying excitement or anger to the model. The more I think about it, the more I realize how hard it is to be sarcastic without using punctuation. Difficult, but not impossible.

It appears that machines have a ways to go before they can recognize the subtitles of satire. Maybe that's comforting, the fact that computers are trusting of our word and take us at face value. [Here](https://www.aclweb.org/anthology/Y14-1047.pdf) is a paper where the authors have endeavored to train computers to detect derision, as in some 21st century version of a polygraph machine.