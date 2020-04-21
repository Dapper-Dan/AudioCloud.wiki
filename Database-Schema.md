_users_
| Column Name         | Data Type  | Details                   |
| ------------------  |:----------:| -------------------       |
| id                  | integer    | not null, primary         |
| display name        | string     | not null, indexed, unique |
| email               | string     | not null, indexed, unique |
| full name           | string     | not null                  |
| profile image url   | string     | allow null                |
| password digest     | string     | not null                  |
| session token       | string     | not null, indexed, unique |
| created at          | datetime   | not null                  |
| updated at          | datetime   | not null                  |


***



_tracks_
| Column Name         | Data Type  | Details                   |
| ------------------  |:----------:| -------------------       |
| id                  | integer    | not null, primary         |
| title               | string     | not null, indexed, unique |
| artist_id           | integer    | not null, indexed, unique |
| album art url       | string     | allow null                |
| tags                | string     | allow null, indexed       |
| description         | text       | allow null                |
| track url           | string     | not null, unique          |
| created at          | datetime   | not null                  |
| updated at          | datetime   | not null                  |

