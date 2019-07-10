Building the Model:

1. Import JSON data prepared by David with categorized dates
![](https://user-images.githubusercontent.com/46009245/60940046-fd493580-a28e-11e9-99f9-9445c648a9c7.JPG)

2. Data is in raw form - convert data to pandas dataframe
![](https://user-images.githubusercontent.com/46009245/60940281-bd368280-a28f-11e9-97cb-bd76335bbc15.JPG)

3. Take a look at the spread of the data
![](https://user-images.githubusercontent.com/46009245/60940306-db9c7e00-a28f-11e9-94c4-e8927aab84bc.JPG)

4. Pre-process the text 
- clean up upper casing/punctuation/symbols/spacing
- Delete stop words
![](https://user-images.githubusercontent.com/46009245/60940808-a6912b00-a291-11e9-8602-c3b65ef0768d.png)

5. Some of the rows have little to no content (threshold: less than 100 words)
- Delete these data entries to reduce risk of error in the model (about 100 entries deleted)
![](https://user-images.githubusercontent.com/46009245/60940836-c9234400-a291-11e9-8d94-453254c65bb9.png)

6. Split the data set into training/testing set
- Because the data is so heavily biased towards the holding parameter, stratify the sampling (700 from each category)
- Unfortunately, because of this, we are losing a lot of valuable data. If more time was permissible, I could run multiple iterations for each model each with different random samples from the large bin
![](https://user-images.githubusercontent.com/46009245/60940864-ddffd780-a291-11e9-83ec-736d70b72d50.png)
![](https://user-images.githubusercontent.com/46009245/60940884-f1ab3e00-a291-11e9-8ef7-b751db526e90.png)

7. Data has now been converted, cleaned, prepped, and split
- Run 5 different text classification models
- Models to be evaluated on accuracy score, recall, and precision
![](https://user-images.githubusercontent.com/46009245/60940911-0be51c00-a292-11e9-9660-440fa84186f2.png)

8. Choose best model
- Random Forests gave me the best results with accuracy over 60% across the board
![](https://user-images.githubusercontent.com/46009245/60940743-692c9d80-a291-11e9-8ac4-bba1bcd55c75.png)

