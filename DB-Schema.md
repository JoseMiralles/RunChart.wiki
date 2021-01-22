# DB Schema

### - [Visual Chart](https://docs.google.com/drawings/d/1mJNiNatUZ7E-DGURKfxGpb-bAn2RqJA6Oep5XZtZWvw/edit?usp=sharing)

## Users

| **name**          | **datatype** | **details**                   |
|-------------------|--------------|-------------------------------|
| `id`              | integer      | required, primary key, unique |
| `username`        | string       | required, indexed, unique     |
| `email`           | string       | required                      |
| `first_name`      | string       | required                      |
| `last_name`       | string       | required                      |
| `username`        | string       | required, indexed, unique     |
| `password_digest` | string       | required                      |
| `session_token`   | string       | required, indexed, unique     |
| `created_at`      | datetime     | required                      |
| `updated_at`      | datetime     | required                      |

## Routes
Using [Google's polyline encoding algorithm](https://developers.google.com/maps/documentation/javascript/geometry#Encoding)  to encode / decode routes into strings (thanks Daniel).
| **name**     | **datatype**      | **details**                   |
|--------------|-------------------|-------------------------------|
| `id`         | integer           | required, primary key, unique |
| `creator_id` | integer           | required, foreign key         |
| `name`       | string            | required                      |
| `route`      | string            | required                      |
| `lat`        | float             | required, indexed             |
| `lng`        | float             | required, indexed             |
| `created_at` | datetime          | required                      |
| `updated_at` | datetime          | required                      |

## Friendships (Join)

| **name**     | **datatype** | **details**                   |
|--------------|--------------|-------------------------------|
| `id`         | integer      | required, primary key, unique |
| `user1_id`   | integer      | required, foreign key         |
| `user2_id`   | integer      | required, foreign key         |
| `accepted`   | bool         | required                      |
| `created_at` | datetime     | required                      |
| `updated_at` | datetime     | required                      |

# Bonus stuff:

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