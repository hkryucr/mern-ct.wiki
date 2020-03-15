# Database Schema

- users


| column name            | data type             | details                |
|------------------------|-----------------------|------------------------|
| `id`                   | integer               | not null, primary key  |
| `username`             | string                | not null               |
| `email`                | string                | not null               |
| `password`             | string                | not null               |
| `zipcode`              | string                |                        |
| `birthday`             | date                  |                        |
| `food_restriction`     | Schema.Types.ObjectId | ref: "foodRestriction" |
| `monetary_restriction` | integer               | 1-4                    |

