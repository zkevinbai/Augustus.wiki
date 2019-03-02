# users
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| username        | string         | not null                  |
| email           | string         | not null, indexed, unique |
| password_digest | string         | not null                  | 
| session_token   | string         | not null, indexed, unique | 
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* index on `session_token, unique: true`

# notebooks
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| notebook_title  | string         | not null, indexed, unique |
| user_id         | integer        | not null, indexed         |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* index on `[notebook_title, user_id]`, unique: true
* index on `notebook_title`
* index on `user_id`

# notes
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| note_title      | string         |                           |
| note_body       | string         |                           |
| notebook_id     | integer        | not null, indexed         |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* index on `notebook_id`

# tags
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| tag_title       | string         | not null, indexed, unique |
| user_id         | integer        | not null, indexed         |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* index on `tag_title, unique: true`
* index on `user_id

# taggings
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| tag_id          | integer        | not null, indexed, unique |
| note_id         | integer        | not null, indexed, unique |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* `tag_id` references `tags`
* `note_id` references `notes`

