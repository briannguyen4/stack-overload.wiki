# Schema

## Users
|column name|data type|details|
|-----------|---------|-------|
|<code>id</code>          | integer | not null, primary key|
|<code>username</code>    | string  | not null, indexed, unique|
|<code>email</code>       | string  | not null, indexed, unique|
|<code>password_digest</code>| string | not null|
|<code>session_token</code>| string |not null|
|<code>created_at</code>   |datetime |not null|
|<code>updated_at</code>   |datetime | not null|