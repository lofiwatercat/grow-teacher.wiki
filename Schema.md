##`users`
| column name | datatype | details                   |
|------------:|----------|---------------------------|
| id          | bigint   | not null, primary key     |
| username    | String   | not null, indexed, unique |
| email       | String   | not null, indexed, unique |
| created_at  | date     | not null                  |
| updated_at  | date     | not null                  |

