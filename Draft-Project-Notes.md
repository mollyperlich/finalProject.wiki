## Data Collection
* Collect data from New York Times Restful endpoints.
* Two year study period; July 1, 2017 until June 30, 2019
* Up to 10 articles per day; publish date
* Query for the following categories: "Business" "Business Day" "Technology" "Personal Tech" "Politics" 
* Stored within JSON with following schema:
  * title: title of the article
  * category: NY Times category
  * sourceurl: URL of the news article on the NY Times website
  * content: Text of the article
  * publishdate: Date when published on the NY Times
* Use beautifulsoup, part of the bs4 library, to get the article text from the source NY Times.

## Visualization
_Article Details_
* When user selects date on calendar, display the details for that date
* Using AWS DynamoDB to store the details of the NY Times articles
* Each NY Times article loaded as single record within DynamoDB from Jupyter Notebook.
* Created secondary index on date column; as integer; to allow for querying the table.
* Use AWS Lambda function to create rest endpoint to allow UI to get the articles for the date.

## Future
* Multiple datasets. Only using NY Times, use other sources
