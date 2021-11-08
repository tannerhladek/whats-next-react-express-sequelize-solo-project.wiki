![What's Next database schema](https://github.com/tannerhladek/whats-next-react-express-sequelize-solo-project/blob/main/backend/db/images/whats_next.png)

## Users Table
| column_name     | column_type  | constraints      |
|-----------------|--------------|------------------|
| id              | int          | pk, not null     |
| first_name      | varchar(50)  | not null         |
| last_name       | varchar(50)  | not null         |
| username        | varchar(100) | unique, not null |
| email           | varchar(255) | unique, not null |
| hashed_password | varchar(255) | not null         |

## Activities Table
| column_name | column_type  | constraints                           |
|-------------|--------------|---------------------------------------|
| id          | int          | pk, not null                          |
| name        | varchar(255) | not null                              |
| description | text         | not null                              |
| address     | varchar(255) | not null                              |
| city        | varchar(255) | not null                              |
| state       | varchar(2)   |                                       |
| country     | varchar      | not null                              |
| lat         | int          | not null                              |
| lng         | int          | not null                              |
| user_id     | int          | not null, FK (references users table) |

## Bookings Table
| column_name | column_type | constraints                              |
|-------------|-------------|------------------------------------------|
| id          | int         | pk, not null                             |
| activity_id | int         | not null, FK (references activity table) |
| user_id     | int         | not null, FK (references users table)    |
| start_time  | datetime    | not null                                 |

## Activity_Images Table
| column_name | column_type | constraints                              |
|-------------|-------------|------------------------------------------|
| id          | int         | pk, not null                             |
| activity_id | int         | not null, FK (references activity table) |
| url         | varchar     | not null                                 |