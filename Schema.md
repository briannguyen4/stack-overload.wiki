# Schema

## <code>users</code>
| Column name                | Data type   | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>email</code>          | string      | not null, indexed, unique      |
|<code>session_token</code>  | string      | not null, indexed, unique      |
|<code>password_digest</code>| string      | not null                       |
|<code>username</code>       | string      | not null                       |
|<code>reputation</code>     | integer     | not null                       |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

## <code>questions</code>
| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>title</code>          | string      | not null                       |
|<code>body</code>           | text        | not null                       |
|<code>author_id</code>      | integer     | not null, indexed, foreign key |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

## <code>questions</code>

| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>title</code>          | string      | not null                       |
|<code>body</code>           | text        | not null                       |
|<code>author_id</code>      | integer     | not null, indexed, foreign key |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |