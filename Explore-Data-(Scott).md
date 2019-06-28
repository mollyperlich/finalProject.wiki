https://www.yelp.com/dataset/documentation/main

## business.json
Records: 192,604  
Distict Cities: 1204
  
Python to create dataset:  
`business_df = pd.read_json(businessPath, lines=True)`


## review.json
Runtime error when attempt to load the datafile using the same method as business.json:  
  
`OSError: [Errno 22] Invalid argument`

Solution is to use "chunksize" parameter with pandas which loads some chunks. This can be done to load the first 100,000 records or the entire dataset into memory.  It took a few minutes to load the entire file into memory on modern Mac.  

##### Source for solution:  
https://cmdlinetips.com/2018/01/how-to-load-a-massive-file-as-small-chunks-in-pandas/  
https://github.com/pandas-dev/pandas/issues/18152

##### Source code
 
`#- Chunk File`  
`chunkSize = 100000`

`reviewJsonReader = pd.read_json(reviewPath, lines=True, chunksize=chunkSize)`


`#- Load into Dataframe`  
`counter = 0`  
`review_df = pd.DataFrame()`   

`for reader in reviewJsonReader:`
    
    `counter +=1`
    `print(f'Loading data: {counter}')`
    
    `review_df = pd.concat([review_df, reader])`
    
    
`print("Completed loading data")`


##### Useful
There is a column named "useful" and there is a range between 0 and 1241. Potentially attempt to determine which reviews are going to be useful.

