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

## <code>answers</code>
| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>body</code>           | text        | not null                       |
|<code>author_id</code>      | integer     | not null, indexed, foreign key |
|<code>question_id</code>    | integer     | not null, indexed, foreign key |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

## <code>comments</code>
| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>body</code>           | string      | not null                       |
|<code>author_id</code>      | integer     | not null, indexed, foreign key |
|<code>question_id</code>    | integer     | not null, indexed              |
|<code>answer_id</code>      | integer     | not null, indexed              |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

## <code>votes</code>
| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>vote_option</code>    | integer     | not null                       |
|<code>voter_id</code>       | integer     | not null, foreign key          |
|<code>question_id</code>    | integer     | not null, indexed              |
|<code>answer_id</code>      | integer     | not null, indexed              |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |

## <code>tags</code>
| Column name                |Data type    | Details                        |
|----------------------------|-------------|--------------------------------|
|<code>id</code>             | integer     | not null, primary key          |
|<code>title</code>          | string      | not null                       |
|<code>created_at</code>     | datetime    | not null                       |
|<code>updated_at</code>     | datetime    | not null                       |



