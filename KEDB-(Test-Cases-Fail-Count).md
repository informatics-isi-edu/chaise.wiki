## Test Cases Failure Counts
***

Test case description | Count | Recent failure
------- | ------- | -------
getaddrinfo ENOTFOUND dev.isrd.isi.edu dev.isrd.isi.edu:443 | 2 | 10-06-2017
visible column related table with inline inbound fk should display 'None' in markdown disply mode if no data was found | 1 | 10-06-2017
should open a modal search and select a foreign key value | 2 | 10-06-2017
apply different searches | 1 | 10-06-2017
should open a modal search and select a foreign key value | 3 | 10-06-2017
should show a dropdown | 3 | 10-23-2017
History for errorneous Url | 2 | 05-9-2018


## Travis failures
### "This Computer's Local Hostname is Already in Use" Pop-up in OS X or iOS
Sometimes travis will fail because of a popup notification out of our control. Looking at Saucelabs video for the tests shows a popup notification with the above text. We can safely ignore this failure and rerun the build. https://support.saucelabs.com/hc/en-us/articles/115002013093--This-Computer-s-Local-Hostname-is-Already-in-Use-Pop-up-in-OS-X-or-iOS