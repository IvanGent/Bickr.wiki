## `Users`

| column name     | data type | constraints               |
|:---------------:|:---------:|:-------------------------:|
| `id`            | int       | not null, PK              |
| `firstName`     | string    | not null                  |
| `lastName`      | string    | not null                  |
| `age`           | int       | not null                  |
| `email`         | string    | not null, unique, indexed |
| `hashedPassword`| string    | not null                  |
| `createdAt`     | timestamp | not null                  |
| `updatedAt`     | timestamp | not null                  |

- unique index on email