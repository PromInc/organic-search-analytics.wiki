# CRON Functionality

## Version Available
This functionality was added in version 2.5.2

## Example Scripts
### OSX
> 0 1 * * * data-capture-run.php googleSearchAnalytics 'http://yourdomain.com/' `date -v -4d '+%Y-%m-%d'`

## Parameters
A list of what parameters can be passed in can be found at this article:
[Data Capture Parameters](https://github.com/PromInc/organic-search-analytics/wiki/Data-Capture-Parameters)

## Notes
* The most recent date available from Google is 4 days ago.  Adjust the date in your CRON request accordingly.