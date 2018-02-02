# Database Schema

## `users`
| column name     | data type   | details                   |
| --------------- | ----------- | ------------------------- |
| id              | integer     | not null, primary key     |
| email           | string      | not null, indexed, unique |
| password_digest | string      | not null                  |
| session_token   | string      | not null, indexed, unique |
| created_at      | datetime    | not null                  |
| updated_at      | datetime    | not null                  |

## `notebooks`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| title           | string      | not null                       |
| owner_id        | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `owner_id` references `users`

## `notes`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| title           | string      | not null                       |
| description     | string      | not null                       |
| notebook_id     | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `notebook_id` references `notebooks`

## `tags`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| title           | string      | not null                       |
| note_id         | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `author_id` references `users`
+ `note_id` references `notes`