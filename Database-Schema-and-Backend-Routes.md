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


## `Lodgings`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null                  |
| attributes     | string    | not null                  |
| destination_id | integer   | not null

destination_id belongs to destination

## `Activities`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| name           | string    | not null                  |
| attributes     | string    | not null                  |
| destination_id | integer   | not null                  |

destination_id belongs to destination

## `Bookings`

| column name    | data type | details                   |
|----------------|-----------|---------------------------|
| id             | integer   | not null, primary key     |
| destination    | string    | not null                  |
| lodging        | string    | not null                  |
| activities     | string    |                           |

* destination, lodging, and activities are strings because they pull from the names of the tables each individual item is related to.
* each booking must have a destination and lodging, but activities are not required















