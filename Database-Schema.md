## `Users`

| Column Name     | Data Type | Details                   |
| --------------- |:---------:| -------------------------:|
| id              | Integer   | not null, primary key     |
| username        | String    | not null, indexed, unique |
| email           | String    | not null, indexed, unique |
| password        | String    | not null, unique          |
| date            | Date      | not null                  |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Categories`

| Column Name     | Data Type | Details                   |
| --------------- |:---------:| -------------------------:|
| id              | Integer   | not null, primary key     |
| title           | String    | not null, indexed, unique |
| progress        | Integer   | not null, indexed, unique |
| important       | Boolean   | not null, unique          |
| time_id         | Integer   | not null                  |
| date            | Date      | not null                  |

## `Times`

| Column Name     | Data Type | Details                   |
| --------------- |:---------:| -------------------------:|
| id              | Integer   | not null, primary key     |
| Actual Time     | Date      | not null, indexed, unique |
| Expected Time   | Date      | not null, indexed, unique |
| date            | Date      | not null                  |
| category_id            | Date      | not null                  |
| goal_id           | Date      | not null                  |

## `Goals`

| Column Name     | Data Type | Details                   |
| --------------- |:---------:| -------------------------:|
| id              | Integer   | not null, primary key     |
| Actual Time     | Date      | not null, indexed, unique |
| Expected Time   | Date      | not null, indexed, unique |
| date            | Date      | not null                  |