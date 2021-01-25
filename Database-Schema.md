![image](https://user-images.githubusercontent.com/39279427/105721381-1dc8f700-5eea-11eb-8c3c-e4af79513a18.png)

# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string(30) | not null, unique |
| email | string(256) | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

# Profile
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| name | string | not null, unique |
| bio | text | not null, unique |
| createdAt | datetime | not null |
| updated | datetime | not null|

# Listings
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| name | string | not null, unique |
| host | int | not null, unique |
| content | text | not null |
| images | images | not null, unique |
| dailyPrice | int | not null, unique |
| city | string | not null |
| state | string | not null |
| zipcode | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

# Messages
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| toUserId | int | not null, unique |
| fromUserId | int | not null, unique |
| content | text | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

# Inbox
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| messageId | int | not null, unique |
| inboxOwner | int | not null, unique |
| createdAt | datetime | not null |
| updated | datetime | not null|