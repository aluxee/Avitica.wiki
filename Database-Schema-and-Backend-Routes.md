# Database Schema and Backend Routes


## Database Schema

<img width="782" alt="avitica_db_schema" src="https://github.com/aluxee/Avitica/assets/110352109/f09d2727-3996-4e23-aa5a-5f469a3d58e0">



## Backend Routes

### Users
`GET /api/users`

* Returns the information of all users


`GET /api/users/:id`

* Returns information of one specific user


### Auth
`GET /api/auth/`

* Returns the information for the logged in user


`POST /api/auth/signup`

* Signs up a new user


`POST /api/auth/login`

* Logs in a user


`DELETE /api/auth/`

* Logs out a user


### Tasks

`GET /api/tasks`

* Gets information for all tasks

`POST /api/tasks/new`

* Creates a new task


`EDIT /api/tasks/:id`

* Updates a specific task


`DELETE /api/tasks/:id`

* Deletes a specific task




________________________________________
### Market (Will not be in database)

`GET /api/market/market-items`
* Retrieves all market items in the market


`POST /api/market/market-items/:id`

* Places a specific market item in the cart


`DELETE /api/market/market-items/:id`

* Removes a specific market item from the cart

________________________________________
### Checklists

`GET /api/checklist`

* View all items inside your checklist


`POST /api/checklist/items/:id`

* Posts a new item inside of the checklist


`EDIT /api/checklist/items/:id`

* Edit the note of an item inside of the checklist


`DELETE /api/checklist/`

* Removal of a checklist, usually a mark of completion

`DELETE /api/checklist/items/:id`

* Removal of a checklist item, usually a mark of its completion


### Avatar

[external API] - [GET, POST]
