Determine which reviews are positive and which are negative.
5, 4: Positive
3: neutral
1, 2: Negative

### 1 Get Data
Load into pandas from review.json

### 2 Clean
Not sure what is necessary here

### 3 Vectorization
Create matrix with one column for every unique word and then the row is 0,1 if that word appears in the review.

### 

https://towardsdatascience.com/sentiment-analysis-with-python-part-1-5ce197074184


tokenize
https://ucsd.bootcampcontent.com/UCSD-Coding-Bootcamp/UCSDSAN2019DATA1/blob/master/01-Lesson-Plans/22-Big-Data/2/Activities/01-Ins_Pyspark_NLP_Tokens/Solved/nlp_tokens.ipynb

Stop-words
https://ucsd.bootcampcontent.com/UCSD-Coding-Bootcamp/UCSDSAN2019DATA1/blob/master/01-Lesson-Plans/22-Big-Data/2/Activities/04-Ins_Pyspark_NLP_Stopwords/Solved/nlp_stopwords.ipynb

 pip install pyspark
### Classify Yelp Reviews
https://ucsd.bootcampcontent.com/UCSD-Coding-Bootcamp/UCSDSAN2019DATA1/tree/master/01-Lesson-Plans/22-Big-Data/2/Activities/08-Evr_Naive_Bayes_Reviews

Read in the file containing Yelp reviews.
Create a column that adds the length of the review as a feature.

Create a list of transformations to be applied in the Pipeline:


Change positive and negative to an index.
Tokenize the review.
Filter out stopwords.
Calculate term Frequency using HashingTF.
Calculate TF-IDF.

Create a feature vector containing the output from the IDF Model (the last stage in the pipeline) and the length.

Set up the pipeline and and fit it to the data.
Create training and testing data.
Create and fit the Naive Bayes model to the training data.
Predict outcomes using the testing set.
Use MulticlassClassificationEvaluator to evaluate the model on the testing set.





