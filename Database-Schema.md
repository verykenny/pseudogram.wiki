## Users
| Column Name    | Data type | Details          |
|-----------------|-----------|------------------|
| id              | integer   | not null, pk     |
| username        | string    | not null         |
| email           | string    | not null, unique |
| hashed_password | string    | not null         |
| profileImgUrl   | string    |                  |
| created_at      | datetime  | not null         |


## Images 
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| userId      | string    | not null     |
| imageURL    | string    | not null     |
| caption     | string    |              |
| totalLikes  | integer   | not null     |
| created_at  | datetime  | not null     |
 * `userId` references `Users` table

## Likes
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| userId      | integer   | not null, fk |
| imgId       | integer   | not null     |
| created_at  | datetime  | not null     |
 * `userId` references `Users` table
 * `imgId` references `Images` table

## Comments
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| userId      | integer   | not null, fk |
| imgId       | integer   | not null, fk |
| content     | string    | not null     |
| created_at  | datetime  | not null     |
 * `userId` references `Users` table
 * `imgId` references `Images` table

## UserFollowing
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | integer   | not null, pk |
| user_id     | integer   | not null, fk |
| following_id| integer   | not null, fk |
| created_at  | datetime  | not null     |
 * `userId` references `Users` table
 * `following_id` references `Users` table


![pseudogram database schema](https://github.com/verykenny/pseudogram/blob/main/planning/pseudogram-database-schema.png?raw=true)