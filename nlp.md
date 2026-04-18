# NLP

## Text Classification:
Text Classification is a common task in natural language processing (NLP) that involves assigning predefined categories (or labels) to a given text based on its content. This can be useful in applications like spam detection, sentiment analysis, and topic labeling.

### Familiar with Terminologies
Before understanding Vectorization, below are the few terms that you need to understand.

1. **Document**: A document is a single text data point. For Example, a review of a particular product by the user
2. **Corpus**: It a collection of all the documents present in our dataset.
3. **Feature**: Every unique word in the corpus is considered as a feature.

> For Example, Let’s consider the 2 documents shown below:

### Sentences:
>Dog hates a cat. It loves to go out and play.

>Cat loves to play with a ball.

>We can build a corpus from the above 2 documents just by combining them.

### Corpus = “Dog hates a cat. It loves to go out and play. Cat loves to play with a ball.” 

And features will be all unique words: 

### Fetaures: [‘and’, ‘ball’, ‘cat’, ‘dog’, ‘go’, ‘hates’, ‘it’, ‘loves’, ‘out’, ‘play’, ‘to’, ‘with’]



## How did NLP models learn patterns from text data?
To convert the text data into numerical data, we need some smart ways which are known as vectorization, or in the NLP world, it is known as Word embeddings.
Therefore, Vectorization or word embedding is the process of converting text data to numerical vectors. Later those vectors are used to build various machine learning models. In this manner, we say this as extracting features with the help of text with an aim to build multiple natural languages, processing models, etc. We have different ways to convert the text data to numerical vectors which we will discuss in this article later.