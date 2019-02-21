# Augustus Database Schema

## users
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| email           | string         | not null, indexed, unique |
| password_digest | string         | not null                  | 
| session_token   | string         | not null, indexed, unique | 
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* index on `session_token, unique: true`

## tags
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| tag_text        | string         | not null, indexed, unique |
| tag_id          | string         | indexed, foreign key      | 
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* `tag_id` references `tags`

## notes
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| note_body       | string         |                           |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 

## note_tags_join
| Column Name     | Data Type      | Details                   |
| :---            |     :---:      |          :---             |
| id              | integer        | not null, primary key     |
| tag_id          | integer        | not null, indexed, unique |
| note_id         | integer        | not null, indexed, unique |
| created_at      | datetime       | not null                  | 
| updated_at      | datetime       | not null                  | 
* `tag_id` references `tags`
* `note_id` references `notes`

