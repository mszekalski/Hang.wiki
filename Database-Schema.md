Schema tables

# Users

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id   | integer     | not null, primary key    |
| username     | string       | not null, indexed, unique      |
| email   | string     | not null, index, unique    |
| img_url(profile pic?)     | string       | not null     |
| password_digest   | string    | not null   |
| session_token    | string       | not null, indexed, unique     |
| created_at   | date time     | not null    |
| updated_at     | date time       | not null     |


# Channels/Threads

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id   | integer     | not null, primary key    |
| creator_id   | integer     | not null    |
| topic   | string     | not null, indexed    |
| title   | string     | not null, unique    |
| private (DM/Public Channel)  | boolean     | not null    |
| created_at   | date time     | not null    |
| updated_at     | date time       | not null     |

# Memberships

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id   | integer     | not null, primary key    |
| user_id   | integer     | not null    |
| channel_id   | integer     | not null    |
| created_at   | date time     | not null    |
| updated_at     | date time       | not null     |

# Messages

| column name | data type | details |
| :---         |     :---:      |          ---: |
| id   | integer     | not null, primary key    |
| user_id   | integer     | not null    |
| channel_id   | integer     | not null    |
| body   | string     | not null    |
| created_at   | date time     | not null    |
| updated_at     | date time       | not null     |






