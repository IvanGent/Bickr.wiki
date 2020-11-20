![Database_Schema_image](https://github.com/IvanGent/Bickr/blob/master/backend/images/DatabaseSchema.pdf)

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

- unique index on `email`
- Sequelize `hasMany` `Photos`
- Sequelize `hasMany` `Albums`
- Sequelize `hasMany` `Comments`

## `Photos`

| column name     | data type | constraints              |
|:---------------:|:---------:|:------------------------:|
| `id`            | int       | not null, PK             |
| `path`          | string    | not null                 |
| `userId`        | int       | not null                 |
| `albumId`       | int       |                          |
| `createdAt`     | timestamp | not null                 |
| `updatedAt`     | timestamp | not null                 |

- Sequelize `belongsTo` `User`
- Sequelize `belongsTo` `Album`
- Sequelize `hasMany` `Comments`

## `Albums`

| column name      | data type | constraints              |
|:----------------:|:---------:|:------------------------:|
| `id`             | int       | not null, PK             |
| `name`           | string    | not null                 |
| `userId`         | int       | not null                 |
| `createdAt`      | timestamp | not null                 |
| `updatedAt`      | timestamp | not null                 |

- Sequelize `hasMany` `Photos`
- Sequelize `belongsTo` `User`
- Sequelize `hasMany` `Comments`

## `Comments`

| column name      | data type | constraints              |
|:----------------:|:---------:|:------------------------:|
| `id`             | int       | not null, PK             |
| `comment`        | text      | not null                 |
| `userId`         | int       | not null                 |
| `photoId`        | int       |                          |
| `albumId`        | int       |                          |
| `createdAt`      | timestamp | not null                 |
| `updatedAt`      | timestamp | not null                 |

- Sequelize `belongsTo` `Users`
- Sequelize `belongsTo` `Photos` (or `Albums`)
- Sequelize `belongsTo` `Albums` (or `Photos`)