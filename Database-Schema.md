# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string       | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |


# Recipes
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(255)        | not null | 
| description      | string(255)    | not null |
| user_id | integer       | not null  |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table

# Reviews
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| rating         | integer        | not null | 
| description      | string    | not null |
| user_id | integer       | not null, foreign key  |
| recipe_id | integer       | not null, foreign key |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table
* `recipe_id` references `recipes` table

# Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(50)       | not null, unique | 

# Ingredients
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| name         | string(50)       | not null, unique |
| recipe_id | integer       | not null, foreign key | 
* `recipe_id` references `recipes` table

# Steps
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| step         | integer       | not null, unique | 
| description         | string(50)       | not null, unique | 
| recipe_id | integer       | not null, foreign key |
* `recipe_id` references `recipes` table

# Photos
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| url         | string        | not null | 
| user_id | integer       | not null, foreign key  |
| recipe_id | integer       | not null, foreign key |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table
* `recipe_id` references `recipes` table


# Recipes_Categories
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| recipe_id            | integer       | not null, foreign key  | 
| category_id            | integer       | not null, foreign key  | 

* `recipe_id` references `recipes` table
* `category_id` references `categories` table


![dbschema](https://whelp.s3.amazonaws.com/Broke+and+Hangry+(1).png)