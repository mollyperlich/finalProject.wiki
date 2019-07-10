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
* Identify the 10th percentile and the 90th percentile of r(d_i)

### Labeling A News Article Based on a Single Stock
* Consider a news article N(d_i) that published on d_i date
* if r(d_i) is > 90th percentile then label as "Buy"
* if r(d_i) is < 10th percentile then label as "Sell"
* if neither of the above two "Hold"

### Labeling News articles based on 575 stocks
* Once we have the buy/sell/hold label for each stock for a given day, we use the aggregate counts in each category
* to decide on a label for that day
* We utilize a multivariate normal distribution to simulate 10,000 days worth of stock prices for each stock
* Each stock is labelled as buy/sell/hold for each day of the 10,000 days.
* The aggregate counts of buy/sell/hold for each day is calculated
* This yields a conditional distribution of buy counts while fixing sell/hold, and similarly other way around.
* Conditional distribution can be used to determine 90th percentile of the aggregate counts for a given day
* Based on the 90th percentile of the conditional distributions, a buy/sell/hold label is calculated for a given day.

### Choose Text Analysis Algorithm
* Split labelled data into Train/Test data
* Train the train set and test on the test set