![BeatDown Schema](https://user-images.githubusercontent.com/87467157/160015538-cb326633-d088-425a-bfb4-8452b9c6380b.png)

## User
| column Name   | data type      | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| userName      | varchar(5, 20) | not null         |
| email         | email          | unique, not null |
| profilePic    | varchar        | |
| biography     | text           | |
| twitterLink   | varchar        | |
| instagramLink | varchar        | |
| facebookLink  | varchar        | |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
## Song
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| artistId      | int            | not null         |
| title | varchar | not null |
| musicFile | varchar | not null|
| waveFile | varchar | not null |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
## Playlist
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |

| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |

| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |

| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |

| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |

| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |