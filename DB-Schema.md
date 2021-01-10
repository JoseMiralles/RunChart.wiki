# DB Schema

### - [Visual Chart](https://docs.google.com/drawings/d/1mJNiNatUZ7E-DGURKfxGpb-bAn2RqJA6Oep5XZtZWvw/edit?usp=sharing)

## Users

| **name**          | **datatype** | **details**                   |
|-------------------|--------------|-------------------------------|
| `id`              | integer      | required, primary key, unique |
| `username`        | string       | required, indexed, unique     |
| `password_digest` | string       | required                      |
| `session_token`   | string       | required, indexed, unique     |
| `created_at`      | datetime     | required                      |
| `updated_at`      | datetime     | required                      |

## Runs
I'm not sure if I should store the runs as an array of geolocations (x,y coordinates) in the Runs table directly.

| **name**     | **datatype**      | **details**                   |
|--------------|-------------------|-------------------------------|
| `id`         | integer           | required, primary key, unique |
| `runner_id`  | integer           | required, foreign key         |
| `location`   | string            | required, indexed             |
| `run`        | geolocation[ ] ???| required                      |
| `miles`      | float             | required                      |
| `time`       | float             | required                      |
| `created_at` | datetime          | required                      |
| `updated_at` | datetime          | required                      |

## Comments

| **name**       | **datatype** | **details**                   |
|----------------|--------------|-------------------------------|
| `id`           | integer      | required, primary key, unique |
| `commenter_id` | integer      | required, foreign key         |
| `run_id`       | integer      | required, foreign key         |
| `body`         | string       | required, indexed             |
| `created_at`   | datetime     | required                      |
| `updated_at`   | datetime     | required                      |

## Cheers (Join)

| **name**     | **datatype** | **details**                   |
|--------------|--------------|-------------------------------|
| `id`         | integer      | required, primary key, unique |
| `cheerer_id` | integer      | required, foreign key         |
| `run_id`     | integer      | required, foreign key         |
| `created_at` | datetime     | required                      |
| `updated_at` | datetime     | required                      |

## Friendships (Join)

| **name**     | **datatype** | **details**                   |
|--------------|--------------|-------------------------------|
| `id`         | integer      | required, primary key, unique |
| `user1_id`   | integer      | required, foreign key         |
| `user2_id`   | integer      | required, foreign key         |
| `accepted`   | bool         | required                      |
| `created_at` | datetime     | required                      |
| `updated_at` | datetime     | required                      |