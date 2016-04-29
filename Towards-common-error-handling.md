Some thoughts on common error handling across Chaise apps.

Errors that might be encountered:
- invalid users (e.g. failed authentication).
- session expires. In this case, direct the user to the login page.
- network error
- status 0 and no response text. In this case, attempt a few retry and report an error if the failure is persistent.
- malformed URL or more precisely, malformed fragment identifier in the URL (e.g., `.../#/legacy:dataset...` which is missing the catalog ID)
- catalog does not exist in the server (so its correctly found in the URL but doesn't actually exist on the server)
- schema or table do not exist in the catalog
- column names referenced in the fragment identifier (filters section) don't exist
- bad queries (e.g., a range query on a json column etc)
- data changes (a row is deleted by a different user)
- model changes (even the schema like a table definition could change with columns dropped or added)
- internal errors (ermrest or other servers side bug)
- transient internal errors (mysterious apache stack error 500)

How we might present errors to the user:
- in some cases, when there is a total failure (like when the catalog does not exist) probably all we can do is display a whole page error (like how the record app currently works today)
- however, in other cases the user might be in the middle of using the app and then encounter a transient error (session expires, or network error, etc) and then we might just want to display an error "banner" at the top of the page. For example, "your session has expired _click here_ to login again".
- I doubt we want to use alerts or other modal popups for errors. At least I don't think so at this point, but we should consider it.

Ways to respond to errors:
- error message with no recovery
- error message with an explicit action for the user to take to recover
- automatic retry for the user
- maybe other approaches
