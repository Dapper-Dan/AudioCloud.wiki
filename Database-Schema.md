_USERS_
| Column Name         | Data Type  | Details                   |
| ------------------  |:----------:| -------------------       |
| id                  | integer    | not null, primary key     |
| display name        | string     | not null, indexed, unique |
| email               | string     | not null, indexed, unique |
| full name           | string     | not null                  |
| profile image url   | string     | allow null                |
| password digest     | string     | not null                  |
| session token       | string     | not null, indexed, unique |
| created at          | datetime   | not null                  |
| updated at          | datetime   | not null                  |


***



_TRACKS_
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| id                  | integer    | not null, primary key          |
| title               | string     | not null, indexed              |
| artist_id           | integer    | not null, indexed, foreign key |
| album art url       | string     | allow null                     |
| tags                | string     | allow null, indexed            |
| genre               | string     | not null                       |
| description         | text       | allow null                     |
| track url           | string     | not null, unique               |
| created at          | datetime   | not null                       |
| updated at          | datetime   | not null                       |

***

_COMMENTS_
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| id                  | integer    | not null, primary key          |
| author id           | integer    | not null, indexed, foreign key |
| track id            | integer    | not null, indexed, foreign key |
| body                | text       | not null                       |
| created at          | datetime   | not null                       |
| updated at          | datetime   | not null                       |

***

_LIKES_
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| id                  | integer    | not null, primary key          |
| user id             | integer    | not null, indexed, foreign key |
| track id            | integer    | not null, indexed, foreign key |                   
| created at          | datetime   | not null                       |
| updated at          | datetime   | not null                       |

***

_MESSAGES_
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| id                  | integer    | not null, primary key          |
| author id           | integer    | not null, indexed, foreign key |
| recipient id        | integer    | not null, indexed, foreign key |
| body                | text       | not null                       |                   
| created at          | datetime   | not null                       |
| updated at          | datetime   | not null                       |


_FOLLOWING_
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| id                  | integer    | not null, primary key          |
| author id           | integer    | not null, indexed, foreign key |
| recipient id        | integer    | not null, indexed, foreign key |
| body                | text       | not null                       |                   
| created at          | datetime   | not null                       |
| updated at          | datetime   | not null                       |

