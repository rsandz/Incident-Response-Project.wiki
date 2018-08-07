The application is able to retrieve information from Google Analytics Views and then use it to create incidents based on the user's specifications.

## Configuring Google Analytics##

Go to the incidents page and click on the Google Analytics Settings button.

This page page contains 3 fields:

 - View ID
 - Authentication File Path
 - Metrics to monitor

 ## View ID ##
 This is the view ID for the google analytic view that you would like to get the information from. For more information on views, see [this page.](https://support.google.com/analytics/answer/2649553?hl=en)

 ## Authentication File Path ##
 This is the file path to the authentication file of your google analytics service account. The authentication file is in the form of a JSON file. The authentication/key file would have been downloaded during the creation of your service account.
 
 For more information, see [this page](https://cloud.google.com/iam/docs/understanding-service-accounts).

 ## Metrics to Monitor ##
 This is where you set the conditions that will trigger an incident. During an automated or manual incident check, the app will get a report from google analytics. If any of the conditions set in this field are met, then an incident will be created.
