# CRON Functionality

## What is CRON
CRON (or crontab) is a job scheduler method for running scheduled tasks on Linux/Unix based systems.  Because Mac OS X is based on Linux/Unix it is available to run on those systems as well, however depending on the version of the OS it may not be enabled by default.  Windows does not use CRON as it has Windows scheduler.

## Version Available
This functionality was added in version 2.5.2

## Parameters
A list of what parameters can be passed in can be found at this article:
[Data Capture Parameters](https://github.com/PromInc/organic-search-analytics/wiki/Data-Capture-Parameters)

## Example Scripts
### Linux
> 0 1 * * * /path/to/osa/installation/data-capture-run.php googleSearchAnalytics http://yourdomain.com/ \`date --date='4 days ago' '+\\%Y-\\%m-\\%d'\`

### Linux (multiple domains)
> 0 1 * * * for DOMAIN in http://yourdomain.com/ https://www.example.com; do /path/to/osa/installation/data-capture-run.php googleSearchAnalytics $DOMAIN \`date --date='4 days ago' '+\\%Y-\\%m-\\%d'\`; done;

### OSX
> 0 1 * * * /path/to/osa/installation/data-capture-run.php googleSearchAnalytics 'http://yourdomain.com/' \`date -v -4d '+%Y-%m-%d'\`

## CRON Resources
* CRON time format information: [Cron - Wikipedia](https://en.wikipedia.org/wiki/Cron#Overview)
* CRON time tool: [crontab.guru](https://crontab.guru/)

## CRON on Windows via XAMPP
CRON is not available under Windows or XAMPP.  Some solutions for using the same functionality however can be found here:
http://stackoverflow.com/questions/17442040/setting-up-a-cronjob-in-windows-xampp

## Notes
* The most recent date available from Google is 4 days ago.  Adjust the date in your CRON request accordingly.