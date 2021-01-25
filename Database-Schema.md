# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string(30) | not null, unique |
| email | string(256) | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

![](/Users/juancarloshernandez/desktop/rvstays.png)