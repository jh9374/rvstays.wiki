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

- Users hasMany Listings association
- Users has one-to-one Profiles association
- Users has one-to-one Inboxs association

# Profiles
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| name | string | not null |
| bio | text | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Profiles has one-to-one Users assocation
- Profiles hasMany Messages assocation

# Listings
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| name | string | not null |
| host | int | not null |
| content | text | not null |
| imageUrl | url | not null |
| dailyPrice | int | not nul |
| city | string | not null |
| state | string | not null |
| zipcode | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Listings belongsTo Users assocation

# Messages
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| toUserId | int | not null |
| fromUserId | int | not null |
| content | text | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Messages belongsTo Profiles association
- Messages belongsTo Inboxes association

# Inbox
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| messageId | int | not null |
| inboxOwner | int | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Inbox hasMany Messages association
- Inbox has one-to-one Users association