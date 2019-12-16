# Database Schema

## Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Pins
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| url         | string    | not null              |
| title       | string    | not null, indexed     |
| description | string    | not null              |
| author_id   | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* author_id references users
* index on author_id, unique: true

## Boards
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| visibility  | boolean   | in [true, false]      |
| author_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* author_id references users
* index on author_id, unique: true

## Boards_pins

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| board_id    | integer   | not null, indexed     |
| pin_id      | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on board_id, unique: true
* index on pin_id, unique: true

## Follows

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| follower_id      | integer   | not null, indexed     |
| followed_user_id | integer   | not null, indexed     |
| created_at       | datetime  | not null              |
| updated_at       | datetime  | not null              |

* index on follower_id, unique: true
* index on followed_user_id, unique: true

BONUS:

## Notifications

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| body        | string    | not null, indexed     |
| flag_read   | boolean   | in [true, false]      |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* index on user_id, unique: true

## Interests

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id       | integer   | not null, indexed     |
| interest_type | integer   | not null, indexed     |
| interest_id   | integer   | not null, indexed      |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* index on user_id, unique: true
* index on interest_type, unique: true
* index on interest_id, unique: true