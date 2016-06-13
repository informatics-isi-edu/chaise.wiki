## error code
* 400 bad requests (i.e. the request is badly structured e.g. invalid json or csv input)
* 401 unauthorized (i.e. user need to login, session expire)
  - redirect user to login page
* 403 forbidden (i.e. user doesn't have permission)
  - display an error box, and upon clicking ok, direct them to the project landing page. 
* 404 not found (i.e. malformed url)
* 405 no method 
  - http method not supported on URL 
* 409 conflict on all data methods, unless otherwise stated
  - violation of foreign key constraints including invalid vocabulary reference,   
    * data entry: (default) display error, upon clicking ok, lead them to the data entry form and reload the foreign keys drop-down.
  - unique key violation on entity POST (e.g. the rows with same unique keys already exist)
    * data entry: iterate all the unique key constraints, for those that the client has all the values, do a GET to check whether the entry already exist. If so, there is a collision.  
  - data type violation (e.g. wrong type, out of range numbers, etc. )
    * data entry: use default (e.g. display error). Nice to have: save the draft states so they persists.  
  - bad queries on GET/DELETE (e.g., a range query on a json column etc)
    * data entry: use default
  - unknown column names in defaults query parameter, path expression, filters 
    * data entry: reload the model, check the tags, restart the app if they are different.
      - ermrest: add etag to the schema object that returns
  - unknown schema name or table name
    * ermrestjs: check whether there is a schema/table not found error. 
    * data entry: generate an error message (e.g. bookmark doesn't work) and go to a landing page.  
  - model conflicts could be due to a UI bug or changes made to the model since the UI bootstraped itself.
    * data entry: use default
* 500 internal server error (e.g. ermrest or other servers side bug, mysterious apache stack error 500)
* 503 temporary unavailable
* status 0 and no response text. which could be due to connection timeout/refuse, SSL cert error, DNS error, 

## Error handling approach
### Ways to respond to errors:
- error message with no recovery
- error message with an explicit action for the user to take to recover
- automatic retry for the user
- maybe other approaches

### Data entry
* 409: 
  0. Check that the schema/table exist. If not, generate an error message (e.g. bookmark doesn't work) and go to a landing page.  
  1. reload the model, check the tags, restart the app if they are different.
    * ermrest: add etag to the schema object that returns
  2. iterate all the unique key constraints, for those that the client has all the values, do a GET to check whether the entry already exist. If so, there is a collision. This could be part of validation.
  3. reload the foreign keys drop-down   
  4. display error, upon clicking ok, lead them to the data entry form with existing state and validation errors. (MVP)

### Retry logic
* retry with finite retry with exponential backoff on any potentially transient errors
  - delay = 100 ms
  - max number of retry = 10
  - every retry, set delay = 2 * delay (i.e. 100ms, 200ms, 400ms, 800ms, 1.6s, 3.2s, 6.4s, 12.8s, 25.6s, 51.2s) 
  - If max number of retries is reached, treat as non-transient 
  - while it is retrying, might need to show spinning, retry status, or allow user cancel, so it is clear that the UI is not stuck.  
* transient errors: everything except non-transient errors. Need to execute retry logic. 
* non-transient errors: 
  - 400 bad request
  - 401 unauthorized
  - 403 forbidden

Some thoughts on common error handling across Chaise apps.
## Errors that might be encountered:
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

## How we might present errors to the user:
- in some cases, when there is a total failure (like when the catalog does not exist) probably all we can do is display a whole page error (like how the record app currently works today)
- however, in other cases the user might be in the middle of using the app and then encounter a transient error (session expires, or network error, etc) and then we might just want to display an error "banner" at the top of the page. For example, "your session has expired _click here_ to login again".
- I doubt we want to use alerts or other modal popups for errors. At least I don't think so at this point, but we should consider it.


