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