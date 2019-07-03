_For discussion during the July 3 meeting_

### Summary
One of the visualizations is a calendar that has the ability to display the actual and predicted values for each day. The information to power this is from two source; the calculation of the actual "label" based on the stock results and predicted values from the model.  

_Example of calendar visualization_
![](https://github.com/mollyperlich/finalProject/blob/master/Scott/Images/calendar_Example.png)

### Data Schema
There is a dictionary object, "CalendarData", that contains metadata for an individual day that is to be used within the web page.  A list of these objects is to be used to power the visualizations. The schema of the object is outlined below:  
* date: (int) date for which the value are for, format of "YYYYMMDD"
* predicted: (string) calculated by the model which values include: "Buy", "Sell", "Hold", "Unknown"
* actual: (string) calculated by actual stock performance, values include: "Buy", "Sell", "Hold", "Unknown"

_Example of CalendarData Json_   
![](https://github.com/mollyperlich/finalProject/blob/master/Scott/Images/calendarData_List.png)

### Prepare Data
There is a Jupyter Notebook that is used to prepare the "CalendarData"; Scott/PrepareData_Calendar.ipynb. The code uses the "News_With_Labels.json" to get the "actual" data. The code must be updated to get the "predicted" values once it becomes available; currently all the "predictive" data is "Unknown".

### Questions
##### 1 Predicted: Where to get values?
Once the model has been completed, the list of "CalendarData" must be updated.  Is this completed?  What is the format of the predicted values?
 
##### 2 Actual: Date Range of values?
Confirm that the date range of the calculated values is for the study period of July 1, 2017 until June 30, 2019 (two years)/?

##### 3 Actual: Values calculated for weekends?
What was the logic used for weekends and the calculation of the actual values?  It would appear that no actual calculation was done for articles on Saturday or Sunday.  One approach is to updating the visualization to have "grey" color to highlight that this was not done for those days.

##### 4 Visualization: Amount calendar to show at once?
For the "calendar control", is the entire study period to be displayed at once or a subset, such as for the year 2019?  The REST endpoints can be created based on this design decision; if all displayed at once then the endpoint will return the entire list otherwise the endpoint can have a parameter of the year or date range.

