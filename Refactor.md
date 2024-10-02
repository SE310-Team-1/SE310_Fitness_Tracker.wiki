## What was refactored:
We changed the endpoints used in the backend so that data isn't being passed around in path parameters anymore. Instead, a majority of any data being sent to the backend is now passed within the request body as JSON data.

Before, entities were uniquely identified using different fields such as the date_created for workouts. However, we decided to create an ID field for all entities stored in the database (i.e. exercises, routines, workouts, etc.) to make it much easier to fetch a specific entitity.  This means that the only data that is passed to the backend as a path parameter is the entitity ID, following RESTful principles. 

![image](https://github.com/user-attachments/assets/53dbcc2c-a755-4873-a184-b4cf2b027fe9)
![image](https://github.com/user-attachments/assets/1b9204d6-d52d-418a-b380-510fb8219e9e)



## How this improves maintainability
This refactor greatly improves maintainability since if we wanted to change the kinds of data being passed to the backend, we no longer have to keep changing the endpoints anymore. Instead, we can keep all endpoints the same and only change the request body. This is a lot easier to do since 