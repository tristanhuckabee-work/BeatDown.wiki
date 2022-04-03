![BeatDown Schema](https://user-images.githubusercontent.com/87467157/160015538-cb326633-d088-425a-bfb4-8452b9c6380b.png)

![Schema Link](https://dbdiagram.io/d/622690d461d06e6eadbc4ebe)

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
| musicFile | varchar | unique, not null|
| waveFile | varchar | unique, not null |
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `artistId` references User.id
## Playlist
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
|userId|int|not null|
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `userId` references User.id
## PlaylistJoin
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
|playlistLid|int|not null|
|songId|int|not null|
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `playlistId` references Playlist.id
- `songId` references Song.id
## Like
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
|userId|int|not null|
|songId|int|not null|
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `userId` references User.id
- `songId` references Song.id
## Comment
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
|userId|int|not null|
|songId|int|not null|
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `userId` references User.id
- `songId` references Song.id
## Follow
| column name   | datatype       | details          |
|---------------|----------------|------------------|
| id            | int            | pk, not null     |
|followerId|int|not null|
|followedId|int|not null|
| createdAt     | timestamp      | not null         |
| updatedAt     | timestamp      | not null         |
- `followerId` references User.id
- `followedId` references User.id