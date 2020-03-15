# Database Schema

## `users`

| column name            | data type             | details                |
|------------------------|-----------------------|------------------------|
| `id`                   | integer               | not null, primary key  |
| `username`             | string                | not null                |
| `email`                | string                | not null                |
| `password`             | string                | not null                |
| `zipcode`              | string                |                         |
| `birthday`             | date                  |                         |
| `food_restriction`     | Schema.Types.ObjectId | not null, ref: "foodRestrictions" |
| `groups`               | Schema.Types.ObjectId | not null, ref: "groups"           |
| `monetary_restriction` | string                | not null, length: { min: 1, max: 4 } |
| `created_at`           | datetime              | not null                |
| `updated_at`           | datetime              | not null                |

## `businesses`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `business_name`        | string    | not null, indexed         |
| `yelp_url`             | string    |                           |
| `coordinate_latitude`  | string    | not null, indexed         |
| `coordinate_longitude` | string    | not null, indexed         |
| `categories`           | Schema.Types.ObjectId    | ref: categories|
| `hours`                | Schema.Types.ObjectId    | ref: hours |
| `phone`                | string    | not null                  |
| `review_count`         | integer   | not null                  |
| `price`                | string    | not null                  |
| `rating`               | string    | not null                  |
| `zipcode`              | string    | not null                  |
| `country`              | string    | not null                  |
| `state`                | string    | not null                  |
| `city`                 | string    | not null                  |
| `address1`             | string    | not null                  |
| `address2`             | string    |                           |
| `address3`             | string    |                           |
| `is_closed`            | boolean   | not null                  |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

## `groups`

| column name          | data type             | details                          |
|----------------------|-----------------------|----------------------------------|
| id                   | integer               | not null, primary key            |
| group_name           | string                | not null                         |
| start_time           | date                  | not null                         |
| end_time             | date                  | not null                         |
| users                | Schema.Types.ObjectId | ref: users                       |
| food_restriction     | Schema.Types.ObjectId | ref: "foodRestrictions"          |
| monetary_restriction | string                | 1-4                              |
| is_split             | boolean               | not null // let's check this out |
| voted_businesses     | hash                  | key: businessId, value: counts   |
| `created_at`         | datetime              | not null                         |
| `updated_at`         | datetime              | not null                         |

## `hours`
| column name    | data type | details                         |
|----------------|-----------|---------------------------------|
| `id`           | integer   | not null, primary key           |
| `is_overnight` | boolean   | not null                        |
| `start`        | string    | not null                        |
| `end`          | string    | not null                        |
| `day`          | integer   | not null                        |
| `business_id`  | integer   | not null, indexed, foreign key  |
| `created_at`   | datetime  | not null                        |
| `updated_at`   | datetime  | not null                        |

## `categories`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `name`            | string    | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

## `categorizing`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `business_id`     | integer   | not null, indexed, foreign key |
| `category_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `food_restrictions`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `restriction` | string    | not null              |
| `created_at`| datetime  | not null              |
| `updated_at`| datetime  | not null              |

## `food_restricting`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `food_restriction_id`     | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |