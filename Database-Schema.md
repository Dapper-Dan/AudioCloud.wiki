`users`
| Column Name         | Data Type  | Details                   |
| ------------------  |:----------:| -------------------       |
| `id`                  | integer    | not null, primary key     |
| `display_name`        | string     | not null, indexed, unique |
| `email`               | string     | not null, indexed, unique |
| `full_name`           | string     | not null                  |
| `profile_image_url`   | string     | allow null                |
| `password_digest`     | string     | not null                  |
| `session_token`       | string     | not null, indexed, unique |
| `created_at`          | datetime   | not null                  |
| `updated_at`          | datetime   | not null                  |


***



`tracks`
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| `id`                  | integer    | not null, primary key          |
| `title`               | string     | not null, indexed              |
| `artist_id`           | integer    | not null, indexed, foreign key |
| `album_art_url`       | string     | allow null                     |
| `tags`                | string     | allow null, indexed            |
| `genre`               | string     | not null                       |
| `description`         | text       | allow null                     |
| `track_url`           | string     | not null, unique               |
| `created_at`          | datetime   | not null                       |
| `updated_at`          | datetime   | not null                       |

***

`comments`
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| `id`                 | integer    | not null, primary key          |
| `author_id`           | integer    | not null, indexed, foreign key |
| `track_id`            | integer    | not null, indexed, foreign key |
| `body`               | text       | not null                       |
| `created_at`          | datetime   | not null                       |
| `updated_at`          | datetime   | not null                       |

***

`likes`
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| `id`                  | integer    | not null, primary key          |
| `user_id`             | integer    | not null, indexed, foreign key |
| `track_id`           | integer    | not null, indexed, foreign key |                   
| `created_at`          | datetime   | not null                       |
| `updated_at`          | datetime   | not null                       |

***

`messages`
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| `id`                  | integer    | not null, primary key          |
| `author_id`          | integer    | not null, indexed, foreign key |
| `recipient_id`        | integer    | not null, indexed, foreign key |
| `body`                | text       | not null                       |                   
| `created_at`          | datetime   | not null                       |
| `updated_at`          | datetime   | not null                       |

***

`following`
| Column Name         | Data Type  | Details                        |
| ------------------  |:----------:| -------------------            |
| `id`                  | integer    | not null, primary key          |
| `follower_id`         | integer    | not null, indexed, foreign key |
| `followee_id`         | integer    | not null, indexed, foreign key |                  
| `created_at`          | datetime   | not null                       |
| `updated_at`          | datetime   | not null                       |

