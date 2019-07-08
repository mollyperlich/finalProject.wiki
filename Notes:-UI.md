### Endpoint: Get Articles
AWS Lambda function has been created with API gateway to read information from DynamoDB. Has query string parameter, "searchdate", that accepts date to get values for.  Format of "YYYYMMDD"  
  
https://uj8rutay82.execute-api.us-west-2.amazonaws.com/default/getArticlesForDate?searchdate=20190108

### Endpoint: Get Calendar Data
Data required to power the calendar visualization is stored within AWS S3. It is a JSON that is a list of dictionaries. Currently it is just one file with all the data; multiple files can be created for each year and then deployed to S3 if required.  The dictionaries have the following schema:
* "date"; (int) date of the calculation; YYYYMMDD
* "predicted": (string) model calculation; "Buy", "Sell", "Hold", "Unknown"
* "actual": (string) calculated from actual stock results; "Buy", "Sell", "Hold", "Unknown"

_Version 1:_  
https://finalprojectcalendardata.s3-us-west-2.amazonaws.com/calendarData_2.json  
  
_Version 2:_  
https://finalprojectcalendardata.s3-us-west-2.amazonaws.com/calendarData_3.json



#### Monday
# Calendar Data
New file created based on recent change in calculation

# Change parameters to articleForDate.updateArticlesDetails
Now includes "actualResult" (string) that is used to change the color of the div that includes the actual data. Use same method to store property with rect; potentially this is already done when setting color.

# Update style.css with colors from calendar
The articles shows div with change in background based on the actual results; 