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
