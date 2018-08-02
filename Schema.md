## Users

| Column Name      | Data Type     | Details                      |
| ---------------- |:-------------:| ----------------------------:|
| id               | integer       | not null, primary key, unique|
| username         | string        | not null, indexed, unique    |
| first_name       | string        | not null                     |
| last_name        | string        | not null                     |
| email            | string        | not null, indexed, unique    |
| img_url          | string        | not null                     |
| password_digest  | string        | not null                     |
| session_token    | string        | not null, indexed, unique    |
| phone_number     | string        | not null, indexed, unique    |
| card_digest      | string        | not null, indexed, unique    |
| updated_at       | datetime      | not null                     |
| created_at       | datetime      | not null                     |


## Coins

| Column Name      | Data Type     | Details                      |
| ---------------- |:-------------:| ----------------------------:|
| id               | integer       | not null, primary key, unique|
| name             | string        | not null                     |
| abbrev           | string        | not null, unique             |
| price            | integer       | not null                     |
| updated_at       | datetime      | not null                     |
| created_at       | datetime      | not null                     |


## Ownerships

| Column Name      | Data Type     | Details                       |
| ---------------- |:-------------:| -----------------------------:|
| id               | integer       | not null, primary key, unique |
| user_id          | integer       | not null, indexed, foreign_key|
| coin_id          | integer       | not null, indexed, foreign_key|
| amount           | integer       | not null                      |
| updated_at       | datetime      | not null                      |
| created_at       | datetime      | not null                      |


## Cards

| Column Name      | Data Type     | Details                       |
| ---------------- |:-------------:| -----------------------------:|
| id               | integer       | not null, primary key, unique |
| owner_id         | integer       | not null, indexed, foreign_key|
| card_num_digest  | string        | not null                      |
| updated_at       | datetime      | not null                      |
| created_at       | datetime      | not null                      |


## Dates

| Column Name      | Data Type     | Details                       |
| ---------------- |:-------------:| -----------------------------:|
| id               | integer       | not null, primary key, unique |
| date             | datetime      | not null                      |
| updated_at       | datetime      | not null                      |
| created_at       | datetime      | not null                      |


## Coin Prices

| Column Name      | Data Type     | Details                       |
| ---------------- |:-------------:| -----------------------------:|
| id               | integer       | not null, primary key, unique |
| date_id          | integer       | not null, indexed, foreign_key|
| coin_id          | integer       | not null, indexed, foreign_key|
| price            | float         | not null                      |
| updated_at       | datetime      | not null                      |
| created_at       | datetime      | not null                      |
