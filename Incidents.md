Should an Incident occur within your projects (i.e. Security Breeches), you can log that incident in the application and it will automatically generate a report for you.

The report gives data on logs that have happened in the days preceeding the incident. It also gives the most likely logs using an algorithm that takes into account log hours(TODO).

## The Incidents Dashboard ##
Accesing the incidents dashboard bcan be done by going to the admin tab and clicking on incidents.
This will take you to the incidents dashboard where you will see some of the previous incidents and a control panel of operations regarding incidents

## Creating a New Incident ##
Incidents can be created both **manually** and **autoatically**, however, manual creation can only be done by _administrators_. There are 3 ways that incidents can be created:
 - Using the New Incident Form
 - Sending a Post Request to the Incidents API (TODO)
 - Setting conditions on Google Analytics Metrics

#### Information that you need ####
When creating a new incident, you will need to provide the following:
- The Name of the Incident
- The Date and Time of the Incident

The following are optional parameters that you can provide:
- The User who created the incident
- Whether the incident was automated (Default: TRUE)
- Description of the Incident

If you are Posting or Passing the Data to the API, then you will need to provide this in a JSON file. It should look like:
```JSON
{
    BLAH Im a JSON FILE //TODO:
}
```
### Automated Notification ###
The user can automatically receive email notifications for new incidents. Enabling this can be done within the Admin Settings of the user.
This is useful in cases where reports are automatically created.

## Using the Incidents Form ##
The manual incident creation form can be found in the investigation dashboard.
Clicking on the the *New Incident* Tab will direct you to a form that makes a new incident.

## Viewing Reports ##
Reports can be viewed by clicking on the view reports button located in the dashboard. Alternatively, if you receive email notifications regarding new incidents, then a link has also been provided within the email.


## Google Analytics Integration ##
See [this page.](Google-Analytics.md)
