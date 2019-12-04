# Database Schema
## `users`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `email`     | string    | not null, unique, indexed |
| `password_digest` | string | not null |
| `session_token` | string | not null, unique, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `posts`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `author_id` | integer | not null, indexed |
| `friend_id` | integer | optional |
| `body` | text | not null |
| `hidden` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `comments`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `post_id` | integer | not null, indexed |
| `author_id` | integer | not null, indexed |
| `body` | text | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `profiles`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `user_id` | integer | not null, indexed |
| `name` | string | not null |
| `phone_number | string | optional |
| `address` | string | optional |
| `bio` | text | optional |
| `profile_img_url` | string | optional |
| `cover_img_url` | string | optional |
| `birth_date` | datetime | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `friends`
| column name | data type | details |
| ----------- | --------- | ------- |
| `id`        | integer   | not null, primary key |
| `requester_id` | integer | not null, indexed |
| `requestee_id` | integer | not null, indexed |
| `request_status` | boolean | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

