Welcome to the OpenBasil wiki!

# Database Schema


###  Users


| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed         |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


### Restaurants

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| category    | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

## Reservations

| Column Name      | Data Type | Details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| user_id          | integer   | not null, indexed     |
| restaurant_id    | integer   | not null, indexed     |
| reservation_time | time      | not null              |
| reservation_date | date      | not null              |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |


## Reviews

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, indexed     |
| restaurant_id | integer   | not null, indexed     |
| body          | string    | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |