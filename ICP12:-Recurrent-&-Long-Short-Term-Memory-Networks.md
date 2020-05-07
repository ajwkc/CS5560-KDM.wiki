## Recurrent Neural Networks

An RNN will learn from its own output: while training, it will route is output back as input, and attempt to minimize its loss a number of times. In this exercise we will use an RNN to distinguish between normal, relevant email messages ("ham") and unwanted junk messages ("spam").

However, there is a catch: our dataset is unbalanced. That is, it contains more examples classified as "ham" than as "spam". Will this impair the accuracy of our model? If so, can we fix it? Let's find out!

### Sampling the Data

For our first iteration, we will sample the data normally, without altering the ratio of "ham" messages to "spam" messages. This will give us an idea of what sort of results our model can produce after training.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/01.png)

The "ham" tags outnumber the "spam" tags almost seven times. We'll leave this 7:1 ratio alone for now.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/02.png)

Training our model takes little time. Our accuracy starts around 88%, and improves with each successive epoch, reaching a maximum accuracy of 98%. Wonderful! Still, I wonder if we could inch our way closer to 100%...

### Balancing the Data

One way we can account for our unbalanced dataset is by oversampling the minority class, or undersampling the majority class. This means we'll either duplicate data items from the "spam" set so that it is represented more as the model goes through training, or we'll reduce the possible selections from the "ham" category to achieve the same balanced idea.

How do we accomplish this? I admit that I spent a lot of time searching for solutions. Since I lack experience with `pandas`, I came up short to most of the soultions I found. I tried to configure the `RandomOverSampler` and `RandomUnderSampler` classes from the `imblearn` module, but I kept encountering dimensionality and datatype errors. I'd like to learn these functions in the future, but I'll have to get my feet wet with `pandas` first.

So I gave up. Or did I? What knowledge did I possess that could get to my destination, albeit in a roundabout way? What if I instead just modified the `.csv` that was being read into the dataframe? If I altered the `.csv` with a balanced number of entries, I could simply read new files and repeat the network training as before.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/03.png)

Here's where I began. I created two new files, one for my oversampled data and another for my undersampled data. `fields` is the header line from the original file. I read through the original file, and extracted every line labeled "ham" or "spam", appending them to their appropriate list.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/04.png)

Time to write the new `.csv` files. To prepare them first, I had to finalize the lists to be written to them. For the oversampled list, I duplicated the "spam" examples 6 times, to get closer to a 1:1 ratio between "ham" and "spam". For the undersampled list, I cut the number of "ham" examples to 750, to also achieve a 1:1 ratio but with less total data items. In the future I'd like to randomly select these items, instead of just scraping the first 750 from the top of the list.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/05.png)

Now we'll write each list to its new file, and we'll repeat the training for both new files!

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/06.png)

### Oversampling

Here's a graph of the oversampled dataset. The "spam" examples slightly outnumber "ham", but they're close enough to even for me.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/07.png)

Training took much longer before the loss plateaued. Also, the accuracy was not as initially high as in the original dataset. Yet, this model reaches an accuracy of 99%. Sweet.

### Undersampling

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/08.png)

The sizes of the "ham" and "spam" examples are even closer to each other than before. However, we've had to trade out the total number of training items available to our model. One disadvantage of this model is a reduction in the training data diversity. Still, we are picking 15% of the data to use as a test set each time.

![](https://github.com/ajwkc/CS5560-KDM/blob/master/wiki/ICP12/09.png)

This model also took longer to train, and the results are great, but not as great as before. It achieved an accuracy of 95%. Still good, but not as near perfect as the previous two models.

## Conclusion

Even though the initial dataset was unbalanced, the model still performed well after training. Oversampling the minority class allowed for marginal improvements, while undersampling let the model accuracy slide a bit. Undersampling restricts the amount of data the model has available for training, and my current setup does not randomize the data picked from the majority class.

Both the oversampled and undersampled datasets had a near 1:1 ratio for both classifications. Perhaps the ratio is not as important as the sheer volume of data that the model may use for training.