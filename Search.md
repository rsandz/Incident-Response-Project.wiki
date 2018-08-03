The Search Page allows the user to search for specific logs that have been stored in the database.

## Searching with Keywords ##

Searching with Keywords is as simple as enetring the keywords into the search box and searching.

Keywords searches can be further customized by selecting the search type:
 - **all** - All keywords must be present in the log in order for it to be a valid result
 - **any** - Any of the keywords can be in the log for it to be a valid result

Keywords can also be limited to search in certain aspects of the log (i.e. Usernames, Team names, etc.)

## Searching with Filters ##
Searching can also be filtered out with user-specified filters. Simply open the filter box and select the parameters that you would like your search results to have.

You can limit your searches to only certain:
 - Projects
 - Teams
 - Users
 - Actions
 - Action Types
 - Dates

Please note that if the _To Date_ is before the _From Date_, then no search results will be created.

## The Results Page ##
The results page shows the result for your search. Pages have search results limited to what is set in the `per_page` variable in the configuration file, however, you can use the pagination at the bottom of the page to browse through all the results.

The Results page also allows you to change the sorting of the results. This can be done using the top-right dropdown menus.