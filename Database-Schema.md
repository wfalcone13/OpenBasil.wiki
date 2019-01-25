Welcome to the OpenBasil wiki!

# Database Schema


###  Users


| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| first_name      | string    | not null,                 |
| last_name       | string    | not null,                 |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on session_token, unique: true

### Restaurants

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null, indexed     |
| category    | integer   | not null, indexed     |
| long        | decimal   | not null              |
| lad         | decimal   | not null              |
| location    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on name
* index on category

## Reservations

| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, primary key          |
| user_id          | integer   | indexed, foreign key           |
| restaurant_id    | integer   | not null, indexed, foreign key |
| reservation_time | time      | not null                       |
| reservation_date | date      | not null                       |
| reservation_num  | integer   | not null                       |  
| created_at       | datetime  | not null                       |
| updated_at       | datetime  | not null                       |

* index on user_id
* index on restaurant_id

## Reviews

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| body          | string    | not null, indexed              |
| stars         | integer   |                                |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on user_id
* index on restaurant_id
* index on body


* index on user_id
* index on restaurant_id
* index on review_id
* index on rating

## Saved

| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| restaurant_id | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* index on user_id
* index on restaurant_id