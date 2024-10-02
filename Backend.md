## Endpoints
Please note that as it stands the backend runs on localhost port 4001. So for now, all endpoint calls must start with `http://localhost:4001`

If the endpoint has `REQUIRES VERIFICATION` above it, it means that a valid authentication cookie must be passed along with any requests to this endpoint. This essentially means that you must ensure users are logged in first before making these requests. 

Once a user is logged in, the cookie should automatically be passed in with any requests made.


## User Endpoints 

### `http://localhost:4001/user/login`

Accepted requests:
* **POST**: Logs the user in and returns authentication cookie in the response , this cookie is used to identify the user. 
    * Request body should be a JSON object with the fields: `username, password`
    * Returns nothing particularly important. The cookie is automatically stored and sent with subsequent requests, so you don't need to do anything.

**NOTE**: The cookie will expire after a day, so a user must log in again after a day passes to acquire a new one.

 
<br />

### `http://localhost:4001/user/signup`

Accepted requests:
* **POST**: Creates a new account with the username and password sent and returns an authentication cookie in the response. If the account already exists, an unsuccessful response is returned instead.
    * Request body should be a JSON object with the fields: `email, password`
    * Returns nothing particularly important. The cookie is automatically stored and sent with subsequent requests, so you don't need to do anything.

**NOTE**: The cookie will expire after a day, so a user must log in again after a day passes to acquire a new one.

<br />

### `http://localhost:4001/user/logout`

Accepted requests:
* **POST**: Logs the user out by terminating the session in the backend and removing the authentication cookie.


## Routine Endpoints

### `http://localhost:4001/routine`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all routines 
    * No request body needed
    * Returns all the routines that were created by the user as an array of objects.
* **POST**: Create a new routine with *no exercises*
    * Request body should be a JSON object with the fields: `name, muscles, date`
    * Returns an object containing the routine id

<br />


### `http://localhost:4000/transaction/page/:pagenumber`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **pagenumber**: The page of transactions you want

Accepted requests:
* **GET**: Gets the (**pagenumber** * 10)th to (**pagenumber** * 10) + 10th transactions, from newest to oldest transaction. In other words, it fetches transaction in chunks of 10. The amount of transactions to get at a time can be changed in `backend/src/services/transactionService.js`
    * No request body needed
    * Returns a `result` object which is an array of fields: `id, amount, title, description, created_at`

<br />

### `http://localhost:4000/transaction/:transactionID`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **transactionID**: The ID of the transaction you want to delete. Remember that you can get a transaction's ID from the array returned by certain endpoints after a GET request.

Accepted requests:
* **DELETE**: Deletes the transaction associated with the user that has the transaction ID specified. This will update the balance accordingly
    * No request body needed.
    * Returns an object with no relevant fields.

