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
* **POST**: Create a new routine with **no exercises** associated. To add exercises, view the exercise endpoints below.
    * Request body should be a JSON object with the fields: `name, muscles, date`
    * Returns an object containing the routine id

<br />


### `http://localhost:4001/routine/:id`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the routine that you are dealing with

Accepted requests:
* **GET**: Gets a specific routine
    * No request body needed
    * Returns the routine with the id that was passed in. If the routine does not exist, a 404 is returned.
* **DELETE**: Deletes a specific routine
    * No request body needed
    * Deletes the routine with the id that was passed in. If the routine does not exist, a 404 is returned.
* **PUT**: Updates a specific routine
    * Request body should be a JSON object with the fields: `name, muscles, date`
    * Updates the routine with the id that was passed in using the JSON object fields. If the routine does not exist, a 404 is returned.

<br />

### `http://localhost:4001/routine/:id/exercises`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the routine that you are dealing with

Accepted requests:
* **GET**: Gets the exercise ids of all exercises associated with the routine id that was passed in.
    * No request body needed
    * Returns an array of exercise ids. If the routine does not exist, a 404 is returned.


## Exercise Endpoints

### `http://localhost:4001/exercise`

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all exercises 
    * No request body needed
    * Returns all the exercises that were created by the user as an array of objects.
* **POST**: Create a new exercise that is associated with the routine whose **routine_id** you passed in. It is very important that the routine_id is passed in when creating an exercise. This is how you add exercises to routines.
    * Request body should be a JSON object with the fields: `name, reps, setsGoal, weight routine_id`
    * Returns an object containing the exercise id

<br />

### `http://localhost:4001/exercise/:id`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the exercise that you are dealing with

Accepted requests:
* **GET**: Gets a specific exercise
    * No request body needed
    * Returns the exercise with the id that was passed in. If the exercise does not exist, a 404 is returned.
* **DELETE**: Deletes a specific exercise
    * No request body needed
    * Deletes the exercise with the id that was passed in. If the exercise does not exist, a 404 is returned.
* **PATCH**: Updates a specific exercise
    * Request body should be a JSON object with the fields: `name, reps, setsGoal, weight routine_id`
    * Updates the exercise with the id that was passed in using the JSON object fields. If the exercise does not exist, a 404 is returned.


## Workout Endpoints

### `http://localhost:4001/workout`

Query Parameters: 
* **date**: The date the workouts were done

**`REQUIRES VERIFICATION`**

Accepted requests:
* **GET**: Gets all workouts (optionally, only those on a certain date)
    * No request body needed
    * Returns all the workouts that were created by the user as an array of objects. If date query parameter is used, only workouts done on the given date is returned.
* **POST**: Create a new workout, with **no exercises** associated with it. Date query parameter has no effect.
    * Request body should be a JSON object with the fields: `date, score`
    * Returns an object containing the workout id

<br />

### `http://localhost:4001/workout/:id`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the workout that you are dealing with

Accepted requests:
* **GET**: Gets a specific workout
    * No request body needed
    * Returns the workout with the id that was passed in. If the workout does not exist, a 404 is returned.
* **DELETE**: Deletes a specific workout
    * No request body needed
    * Deletes the workout with the id that was passed in. If the workout does not exist, a 404 is returned.
* **PUT**: Updates a specific workout
    * Request body should be a JSON object with the fields: `date, score`
    * Updates the workout with the id that was passed in using the JSON object fields. If the workout does not exist, a 404 is returned.

<br />

### `http://localhost:4001/workout/:id/exercises`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the workout that you are dealing with

Accepted requests:
* **GET**: Gets all exercises associated with a workout 
    * No request body needed
    * Returns an array of exercises. If the workout does not exist, a 404 is returned.
* **DELETE**: Deletes all exercises associated with a workout
    * No request body needed
    * Deletes the exercises associated with the workout with the id that was passed in. If the workout does not exist, a 404 is returned.
* **POST**: Adds a list of exercises to a workout
    * Request body should be a JSON object with an array of : `exercise_id, sets_completed`
    * Adds the exercises and sets completed to the workout with the id that was passed in using the JSON object fields. If the workout does not exist, a 404 is returned.

<br />

### `http://localhost:4001/workout/:id/exercises/:exerciseId`

**`REQUIRES VERIFICATION`**

Path Parameters: 
* **id**: The id of the workout that you are dealing with
* **exerciseId**: The id of the exercise in the workout that you are dealing with

Accepted requests:
* **PUT**: Edits the exercise in the workout, mainly used to change the number of sets completed.
    * Request body should be a JSON object with the fields: `sets_completed`
    * Updates the exercise in the workout with the id that was passed in using the JSON object fields. If the workout/exercise does not exist, a 404 is returned.
