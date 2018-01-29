# Database Schema

## `users`
| column name     | data type   | details                   |
| --------------- | ----------- | ------------------------- |
| id              | integer     | not null, primary key     |
| username        | string      | not null, indexed         |
| email           | string      | not null, indexed, unique |
| password_digest | string      | not null                  |
| session_token   | string      | not null, indexed, unique |
| created_at      | datetime    | not null                  |
| updated_at      | datetime    | not null                  |

## `notes`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| title           | string      | not null                       |
| body            | string      | not null                       |
| author_id       | integer     | not null, indexed, foreign key |
| notebook_id     | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `author_id` references `users`
+ `notebook_id` references `notebooks`

## `notebooks`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| name            | string      | not null                       |
| owner_id        | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `owner_id` references `users`

## `tags`
| column name     | data type   | details                        |
| --------------- | ----------- | ------------------------------ |
| id              | integer     | not null, primary key          |
| label           | string      | not null                       |
| note_id         | integer     | not null, indexed, foreign key |
| created_at      | datetime    | not null                       |
| updated_at      | datetime    | not null                       |

+ `author_id` references `users`
+ `note_id` references `notes`