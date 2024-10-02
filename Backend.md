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

### `http://localhost:4000/user/signout`

Accepted requests:
* **GET**: Gets the user's current balance (sum of all income and expenses) in NZD
    * No request body needed
    * Returns a `result` object with the field: `balance`
* **PATCH**: Sets the user's current balance in NZD. This should override the process of adding together all income and expenses, so it could be used to "reset" a users balance.
    * Request body should be a JSON object with the field: `balance`
    * Returns an object with no relevant fields


## Transaction Endpoints
If you want to add more transaction endpoints, follow the convention of: `/transaction/{the desired endpoint}`.

These new endpoints should be registered in `src/backend/routes/transactions.js`. The actual function associated with said endpoint should be placed in `backend/src/controllers/transactionsController.js`

<br />


### `http://localhost:4000/transaction`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all transactions 
    * No request body needed
    * Returns a `result` object which is an array of fields: `id, amount, title, description, created_at`
* **POST**: Creates a transaction (positive amount for income and negative amount for expense). Since the user token is passed alongside this request, this new transaction will be associated with said user. This also automatically updates the user's balance.
    * Request body should be a JSON object with the fields: `amount, title, description`
    * Returns an object with no relevant fields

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

