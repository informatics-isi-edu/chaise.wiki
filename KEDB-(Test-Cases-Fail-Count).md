## Test Cases Failure Counts
***

Test case description | Count 
------- | ------- 
 current values must be disabled.| 1
 should be returned as a 409 error with deletion conflict.| 1
 markdown container must be visible.| 3
 button tooltip be `Delete`.| 1
 should have the correct tooltip.| 4
 should change fk value in form 1.| 1
 it should update the table and title after confirmation.| 1
 Error modal is dismissible in case of conflict/forbidden error while deleting from ellipses| 1
 'View Details' button should have the correct link.| 5
 should render correct markdown with inline preview and full preview button.| 2
 should be displayed.| 4
 After clicking back button initial page should appear| 1
 `Edit` button should be visible to switch to tabular mode.| 3
 clicking on the toggle should change the view to tabular.| 3
 fk_to_f1| 1
 should show all of the related tables in the correct order.| 1
 On click of OK button the page should reload the page without paging condition but with invalid filter conditions| 1
 title should be correct.| 1
 should be visible.| 1
 rows of data should be correct and respect the given page_size.| 5
 `Add` button should be visible.| 3
 should always go to recordset app with correct set of filters.| 4
 On click of OK button the page should redirect to RecordSet| 1
 clicking on `edit` button should open a tab to recordedit page.| 4



## Travis failures
### "This Computer's Local Hostname is Already in Use" Pop-up in OS X or iOS
Sometimes travis will fail because of a popup notification out of our control. Looking at Saucelabs video for the tests shows a popup notification with the above text. We can safely ignore this failure and rerun the build. https://support.saucelabs.com/hc/en-us/articles/115002013093--This-Computer-s-Local-Hostname-is-Already-in-Use-Pop-up-in-OS-X-or-iOS