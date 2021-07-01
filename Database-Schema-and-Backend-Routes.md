**Database Schema and Backend Routes**



## `users`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| username       | string    | not null, unique          |
| email          | string    | not null, indexed, unique |
| hashedPassword | string    | not null, unique          |
| created_at     | datetime  | not null                  |
| updated-at     | datetime  | not null                  |



## `Destinations`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null                  |
| summary        | string    | not null                  |
| images         | string    | not null                  |

## `Lodgings`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null                  |
| attributes     | string    | not null                  |
| destination_id | integer   | not null                  |
| image          | string    | not null                  |

destination_id belongs to destination

## `Activities`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null                  |
| attributes     | string    | not null                  |
| destination_id | integer   | not null                  |
| image          | string    | not null                  |

destination_id belongs to destination



## `Bookings`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null                  |
| destination    | string    | not null                  |
| lodging        | string    | not null                  |
| activities     | string    |                           |
| start_date     | datetime  | not null                  |
| end_date       | datetime  | not null                  |

* user_id belongs to the users table
* destination, lodging, and activities are strings because they pull from the names of the tables each individual item is related to.
* each booking must have a destination and lodging, but activities are not required



## `Reviews`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| user_id        | integer   | not null                  |
| destination_id | integer   |                           |
| lodging_id     | integer   |                           |
| activity_id    | integer   |                           |
| content        | string    | not null                  |

* user_id belongs to user table
* destination_id, lodging_id, and activity_id are nullable because the review can only be about one of them 


## `User`
* /api/User
  * ADD a new User
* /api/User/:id
  * PUT(edit),DELETE a user


## `Bookings`
* /api/Bookings/:id
  * GET a specific booking by primary key
* /api/Bookings/
  * POST a new Booking
* /api/Bookings/:id
  * PUT edit a Booking
* /api/Bookings/:id
  * DELETE a Booking by PK

## `Reviews`
* /api/Reviews
  * ADD, create a new review
* /api/Reviews/:id
  * PUT(edit), DELETE a specific review by PK













