`users`
| column name | datatype | details                   |
|------------:|----------|---------------------------|
| id          | bigint   | not null, primary key     |
| username    | String   | not null, indexed, unique |
| email       | String   | not null, indexed, unique |
| Hashedpassword| String | not null                  |
| created_at  | date     | not null                  |
| updated_at  | date     | not null                  |

* Need to figure out user auth through passports or whatever
* Hashed Passwords?
* has many posts
* has many comments

`posts`
| column name | datatype | details                   |
|------------:|----------|---------------------------|
| id          | bigint   | not null, primary key     |
| Title       | String   | not null, indexed, unique |
| Body        | String   | not null, indexed, unique |
| created_at  | date     | not null                  |
| updated_at  | date     | not null                  |

* belongs to user
* has many items
* has many comments

`item`
| column name | datatype | details               |
|------------:|----------|-----------------------|
| id          | bigint   | not null, primary key |
| Name        | String   | not null, unique      |
| Amount      | int      | not null,             |
| Status      | boolean  | not null              |
| created_at  | date     | not null              |
| updated_at  | date     | not null              |

* belongs to post


`comments`
| column name | datatype | details               |
|------------:|----------|-----------------------|
| id          | bigint   | not null, primary key |
| body        | text     | not null,             |
| created_at  | date     | not null              |
| updated_at  | date     | not null              |

