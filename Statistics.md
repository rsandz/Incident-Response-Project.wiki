## Overview ##

The Stastics Tabs allows the user to view statistics on the logs created depending on their privileges. 

Users will always be able to see statistics related to their account while administrators will be able to see statistics on everyone.

Currently, the statistics tab can show the following statistics:
 - **User statistics** (Your own logs)
 - **Team statistics**
 - **Project Statistics**
 - **Custom Statistics**
     + Currently has 2 custom statistics slots

Furthermore, there is also an option to compare both (1 and 2) custom statistics.

# What does statistics show? #

Statistics will show two graphs:    
 - **The Log Frequency graph** - The amount of logs created
 - **The Hours graph** - The amount of hours put into an activity

## Time Intervals and Navigating ##

Various time intervals setting gives the user a bigger (_or smaller_) picture on the activity that has been occuring. 

The following time intervals are available for the user:
 - Daily (24 Hours)
 - Weekly (7 Days)
 - Monthly (30/31 Days - Depends on _MySQL_ settings)
 - Yearly (365 Days)

Furthermore, the graphs can be navigated using the **Left** and **Right** buttons located at the sides of the graph. If the date that the user is locating far in the past (or the future) then they use the **Jump to Date** Functionality. Simply enter the date and click jump.

## Search Functionality ##

Clicking on the graph will automatically run a search query based on what the graph is showing. This directs the user to a search page, which shows more details on the logs that happened on the datapoint that the user clicked on.

Clicking on the data in the compare page will only search for logs from one of the datasets (i.e. Custom Stats 1 or Custom Stats 2)

## Custom Statistics ##

This is similar to th search functionality. The User will be able to select certain filters for which to get statistics for. Up to 2 custom statistics can be stored for a user during a session. 

If there are no stored statistcs stored in the current session, then the user will be redirected to the filter initialization/creation page. Please note that your previous filters are cleared each time your session ends (i.e. Log out)

If you would like to modify your stored statistics filters, simply click the edit button located near the title of the page.

## Comparing the Custom Statistics ##

The user is also able to compare both the custom statistics that they created. This shows both datasets side by side, which allows the user to compare statistics of different categories during the same time interval.








