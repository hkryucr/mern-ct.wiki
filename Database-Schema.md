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
| `food_restriction`     | Schema.Types.ObjectId | ref: "foodRestrictions" |
| `monetary_restriction` | string                | 1-4                     |
| `created_at`           | datetime              | not null                |
| `updated_at`           | datetime              | not null               

## `businesses`
| column name            | data type | details                   |
|------------------------|-----------|---------------------------|
| `id`                   | integer   | not null, primary key     |
| `business_name`        | string    | not null, indexed         |
| `yelp_url`             | string    |                           |
| `coordinate_latitude`  | string    | not null, indexed         |
| `coordinate_longitude` | string    | not null, indexed         |
| `categories`           | Schema.Types.ObjectId    | ref: categories         |
| `phone`                | string    | not null                  |
| `price`                | string    | not null                  |
| `rating`               | string    | not null                  |
| `zipcode`              | string    | not null                  |
| `country`              | string    | not null                  |
| `state`                | string    | not null                  |
| `city`                 | string    | not null                  |
| `address1`             | string    | not null                  |
| `address2`             | string    |                           |
| `address3`             | string    |                           |
| `is_claimed`           | boolean   | not null                  |
| `is_closed`            | boolean   | not null                  |
| `created_at`           | datetime  | not null                  |
| `updated_at`           | datetime  | not null                  |

* index on `business_name`
* index on `coordinate_latitude`
* index on `coordinate_longitude`

