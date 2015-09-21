For the average user that utilizes the GUI only, these instructions will not be important.  However if you wish to utilize this tool for programatic means, automate it via a CRON job, etc. the following information describes what parameters are necessary.

To initiate the data capture from Google Search Console or Bing Webmaster Tools, a request to `data-capture-run.php` is required with the appropriate GET parameters set.

This table describes what paramaters are available to be set:


|Parameter|Required|Format|Search Engine|Notes|
|---------|--------|------|-------------|-----|
|type|Yes|string|All|**Google**: googleSearchAnalytics<br>**Bing**: bingSearchKeywords|
|domain|Yes|string|All|Must match exactly to how it appears in Google Search Console and/or Bing Webmaster Tools.|
|date|Yes|yyyy-mm-dd|All|**Google**: The date specified is the date for which data will be captured.<br>**Bing**: The date is irrelevant as Bing pulls back all available data for multiple dates regardless of the date specified.  A properly formatted date is still required however.|
|mode|No||||
|row_limit|No|integer|Google|Defaults to max allowed, 5000|
|dimensions|No|string|Google|Comma (,) separate multiple values.|
|filters|No|string|Google|Pipe (&#124;) separate multiple filters with comma (,) separated settings in the order of **dimension** (required), ** expression** (required), **operator** (optional, defaults to ***contains***).|


**NOTE - This page is incomplete**