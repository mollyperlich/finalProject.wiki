### Data Collection
* Historical Stock Price Data for AAPL
* Historical news articles from a news source
* Sample Layout: https://wallmine.com/nasdaq/aapl
* News sources  APIs:  
  News API: https://newsapi.org/  
  New York Times: https://developer.nytimes.com/  
  
   

### Building the daily stock price return model for AAPL
* Consider the price of stock S(d_1) on date d_1
* Consider the price of stock S(d_2) on date d_2
* Daily return r(d_1) for d_1 date is equal to S(d_2)/S(d_1)
* Based on a series of r(d_i) values construct a lognormal model of stock price returns
* Identify the 5th percentile and the 95th percentile of r(d_i)

### Labeling News Articles
* Consider an news article N(d_i) that published on d_i date
* if r(d_i) is > 95th percentile then label as "Buy"
* if r(d_i) is < 5th percentile then label as "Sell"
* if neither of the above two "No Action"

### Choose Text Analysis Algorithm
* Split labelled data into Train/Test data
* Train the train set and test on the test set